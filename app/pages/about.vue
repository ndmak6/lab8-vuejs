<template>
  <div class="container mt-4">
    <h1>So sánh Nuxt.js và Vue.js</h1>

    <table class="table table-bordered">
      <thead>
        <tr>
          <th>Tiêu chí</th>
          <th>Nuxt.js</th>
          <th>Vue.js</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Rendering</td>
          <td>SSR</td>
          <td>CSR</td>
        </tr>
        <tr>
          <td>Routing</td>
          <td>Tự động qua Pages</td>
          <td>Cấu hình thủ công</td>
        </tr>
        <tr>
          <td>Quản lý trạng thái</td>
          <td>Tích hợp Vuex</td>
          <td>Cần cấu hình thêm</td>
        </tr>
      </tbody>
    </table>

    <NuxtLink to="/">⬅ Về trang chủ</NuxtLink>
  </div>
</template>
