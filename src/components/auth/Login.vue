<template>
  <div class="container mt-5">
    <div class="row justify-content-center">
      <div class="col-md-4">
        <div class="card p-4 shadow">
          <h4 class="text-center mb-3 fw-bold">Login</h4>

          <form @submit.prevent="handleLogin">
            <div class="mb-3">
              <label class="form-label">Email</label>
              <input type="email" v-model="email" class="form-control rounded-5" required />
            </div>

            <div class="mb-3">
              <label class="form-label ">Password</label>
              <input type="password" v-model="password" class="form-control rounded-5" required />
            </div>

            <button class="btn btn-dark w-100 rounded-5">
              Login
            </button>
          </form>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const email = ref('')
const password = ref('')

const handleLogin = () => {
  if (email.value && password.value) {
    localStorage.setItem('isLoggedIn', 'true')
    router.push({ name: 'BookList' })
  }
}
</script>
