<template>
  <div class="container mt-4">
    <h2>Employee Management System</h2>

    <!-- success/error message -->
    <p v-if="msg" class="msg">{{ msg }}</p>
    <p v-if="errMsg" class="err-msg">{{ errMsg }}</p>

    <!-- form section -->
    <div class="form-section">
      <h4>{{ isEdit ? 'Update Employee' : 'Add Employee' }}</h4>
      <form @submit.prevent="isEdit ? updateEmp() : addEmp()">
        <div class="row">
          <div class="col-md-6 mb-2">
            <label>Name</label>
            <input type="text" class="form-control" v-model="emp.name" placeholder="Enter name" required>
          </div>
          <div class="col-md-6 mb-2">
            <label>Designation</label>
            <input type="text" class="form-control" v-model="emp.designation" placeholder="Enter designation" required>
          </div>
        </div>
        <div class="row">
          <div class="col-md-6 mb-2">
            <label>Department</label>
            <input type="text" class="form-control" v-model="emp.department" placeholder="Enter department" required>
          </div>
          <div class="col-md-6 mb-2">
            <label>Salary</label>
            <input type="number" class="form-control" v-model="emp.salary" placeholder="Enter salary" required>
          </div>
        </div>
        <button type="submit" class="btn btn-primary mt-2">
          {{ isEdit ? 'Update' : 'Add' }}
        </button>
        <button type="button" class="btn btn-secondary mt-2" v-if="isEdit" @click="cancelEdit()">
          Cancel
        </button>
      </form>
    </div>

    <!-- employee table -->
    <div class="form-section">
      <h4>Employee List</h4>
      <p v-if="loading">Loading...</p>
      <table class="table table-bordered table-striped" v-if="!loading">
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Designation</th>
            <th>Department</th>
            <th>Salary</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="list.length == 0">
            <td colspan="6" style="text-align:center;">No employees found</td>
          </tr>
          <tr v-for="item in list" :key="item.emp">
            <td>{{ item.emp }}</td>
            <td>{{ item.name }}</td>
            <td>{{ item.designation }}</td>
            <td>{{ item.department }}</td>
            <td>{{ item.salary }}</td>
            <td>
              <button class="btn btn-sm btn-warning" @click="editEmp(item)">Edit</button>
              <button class="btn btn-sm btn-danger" @click="showDelete(item.emp)">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- delete confirm box -->
    <div v-if="deleteConfirm" class="confirm-box">
      <div class="confirm-inner">
        <p>Are you sure you want to delete this employee?</p>
        <button class="btn btn-danger" @click="deleteEmp()">Yes, Delete</button>
        <button class="btn btn-secondary" @click="deleteConfirm = false">Cancel</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

// put your mockapi url here
const API_URL ='https://69f834cfdd0c226688ee3dc3.mockapi.io/api/employees'

export default {
  name: 'App',
  data() {
    return {
      list: [],
      emp: {
        name: '',
        designation: '',
        department: '',
        salary: ''
      },
      isEdit: false,
      editId: null,
      msg: '',
      errMsg: '',
      loading: false,
      deleteConfirm: false,
      deleteId: null
    }
  },
  mounted() {
    // load employees when page loads
    this.getEmployees()
  },
  methods: {
    // get all employees
    getEmployees() {
      this.loading = true
      axios.get(API_URL)
        .then(res => {
          console.log('data fetched', res.data)
          this.list = res.data
          this.loading = false
        })
        .catch(err => {
          console.log('error fetching', err)
          this.errMsg = 'Failed to load employees'
          this.loading = false
        })
    },

    // add new employee
    addEmp() {
      let data = {
        name: this.emp.name,
        designation: this.emp.designation,
        department: this.emp.department,
        salary: this.emp.salary
      }
      axios.post(API_URL, data)
        .then(res => {
          console.log('added', res.data)
          this.msg = 'Employee added successfully!'
          this.clearForm()
          this.getEmployees()
          setTimeout(() => { this.msg = '' }, 2000)
        })
        .catch(err => {
          console.log('error adding', err)
          this.errMsg = 'Failed to add employee'
          setTimeout(() => { this.errMsg = '' }, 2000)
        })
    },

    // edit button clicked
    editEmp(item) {
      this.isEdit = true
      this.editId = item.emp
      this.emp.name = item.name
      this.emp.designation = item.designation
      this.emp.department = item.department
      this.emp.salary = item.salary
      // scroll to top
      window.scrollTo(0, 0)
    },

    // update employee
    updateEmp() {
      let data = {
        name: this.emp.name,
        designation: this.emp.designation,
        department: this.emp.department,
        salary: this.emp.salary
      }
      axios.put(API_URL + '/' + this.editId, data)
        .then(res => {
          console.log('updated', res.data)
          this.msg = 'Employee updated successfully!'
          this.isEdit = false
          this.editId = null
          this.clearForm()
          this.getEmployees()
          setTimeout(() => { this.msg = '' }, 2000)
        })
        .catch(err => {
          console.log('error updating', err)
          this.errMsg = 'Failed to update employee'
          setTimeout(() => { this.errMsg = '' }, 2000)
        })
    },

    // show delete confirm box
    showDelete(id) {
      this.deleteId = id
      this.deleteConfirm = true
    },

    // delete employee
    deleteEmp() {
      axios.delete(API_URL + '/' + this.deleteId)
        .then(res => {
          console.log('deleted', res.data)
          this.msg = 'Employee deleted!'
          this.deleteConfirm = false
          this.deleteId = null
          this.getEmployees()
          setTimeout(() => { this.msg = '' }, 2000)
        })
        .catch(err => {
          console.log('error deleting', err)
          this.errMsg = 'Failed to delete employee'
          this.deleteConfirm = false
          setTimeout(() => { this.errMsg = '' }, 2000)
        })
    },

    // clear form
    clearForm() {
      this.emp.name = ''
      this.emp.designation = ''
      this.emp.department = ''
      this.emp.salary = ''
    },

    // cancel editing
    cancelEdit() {
      this.isEdit = false
      this.editId = null
      this.clearForm()
    }
  }
}
</script>

<style>
@import './style.css';
</style>
