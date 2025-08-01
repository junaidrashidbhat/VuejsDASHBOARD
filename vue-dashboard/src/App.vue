<template>
  <div class="dashboard-wrapper">
    <h2>Employee Dashboard</h2>

    <vue-good-table
      :columns="columns"
      :rows="employees"
      :search-options="{ enabled: true }"
      :pagination-options="{ enabled: true, perPage: 5 }"
    />
  </div>
</template>

<script>
import axios from 'axios'
import { VueGoodTable } from 'vue-good-table'
import 'vue-good-table/dist/vue-good-table.css'

export default {
  name: 'App',
  components: {
    VueGoodTable
  },
  data() {
    return {
      employees: [],
      columns: [
        { label: 'ID', field: 'id', type: 'number' },
        { label: 'Name', field: 'name' },
        { label: 'Department', field: 'department' },
        { label: 'Salary', field: 'salary', type: 'number' }
      ]
    }
  },
  mounted() {
    axios.get('http://localhost:3000/api/employees')
      .then(res => {
        this.employees = res.data
      })
      .catch(err => {
        console.error('Error fetching data:', err)
      })
  }
}
</script>

<style scoped>
.dashboard-wrapper {
  max-width: 900px;
  margin: 40px auto;
  font-family: 'Segoe UI', sans-serif;
  padding: 20px;
}

h2 {
  text-align: center;
  font-size: 28px;
  margin-bottom: 20px;
}
</style>
