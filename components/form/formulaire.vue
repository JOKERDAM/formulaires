<template>
  <div class="registration-container">
    <div class="registration-form">
      <div class="form-header">
        <h1>Inscription</h1>
        <div class="header-decoration">
          <div class="decoration-circle"></div>
          <div class="decoration-circle"></div>
          <div class="decoration-circle"></div>
        </div>
      </div>
      
      <form @submit.prevent="handleSubmit" class="form-content">
        <div class="form-group">
          <div class="input-container">
            <input 
              type="text" 
              id="fullName" 
              v-model="formData.fullName" 
              required
              class="form-input"
            >
            <label for="fullName" class="input-label">Nom</label>
            <div class="input-underline"></div>
          </div>
        </div>
        
        <div class="form-group">
          <div class="input-container">
            <input 
              type="email" 
              id="email" 
              v-model="formData.email" 
              required
              class="form-input"
            >
            <label for="email" class="input-label">Email</label>
            <div class="input-underline"></div>
          </div>
        </div>
        
        <div class="form-group">
          <div class="input-container">
            <input 
              type="password" 
              id="password" 
              v-model="formData.password" 
              required
              class="form-input"
            >
            <label for="password" class="input-label">Mot de passe</label>
            <div class="input-underline"></div>
          </div>
        </div>
        
        <div class="form-group">
          <div class="input-container">
            <input 
              type="password" 
              id="confirmPassword" 
              v-model="formData.confirmPassword" 
              required
              class="form-input"
            >
            <label for="confirmPassword" class="input-label">Confirmez mot de passe
            </label>
            <div class="input-underline"></div>
          </div>
        </div>
        
        <div class="form-group">
          <div class="input-container">
            <input 
              type="tel" 
              id="phoneNumber" 
              v-model="formData.phoneNumber"
              class="form-input"
            >
            <label for="phoneNumber" class="input-label">Tel</label>
            <div class="input-underline"></div>
          </div>
        </div>
        
        <div class="checkbox-group">
          <label class="custom-checkbox">
            <input 
              type="checkbox" 
              id="rememberMe" 
              v-model="formData.rememberMe"
            >
            <span class="checkmark"></span>
            Se rappeler de moi
          </label>
        </div>
        
        <div class="checkbox-group">
          <label class="custom-checkbox">
            <input 
              type="checkbox" 
              id="newsletter" 
              v-model="formData.subscribeToNewsletter"
            >
            <span class="checkmark"></span>
            Newsletter
          </label>
        </div>
        
        <button type="submit" class="register-btn">
          <span>Inscription</span>
          <div class="btn-effect"></div>
        </button>
      </form>
      
      <p class="design-credit"></p>
    </div>
    
    <div class="floating-elements">
      <div class="floating-element el-1"></div>
      <div class="floating-element el-2"></div>
      <div class="floating-element el-3"></div>
    </div>
  </div>
</template>

<script setup>
// Réactivité du formulaire
const formData = reactive({
  fullName: '',
  email: '',
  password: '',
  confirmPassword: '',
  phoneNumber: '',
  rememberMe: false,
  subscribeToNewsletter: false
})

// Gestion de la soumission du formulaire
const handleSubmit = () => {
  // Validation des mots de passe
  if (formData.password !== formData.confirmPassword) {
    alert('Passwords do not match!')
    return
  }
  
  // Ici, vous pouvez ajouter la logique d'envoi du formulaire
  console.log('Form submitted:', formData)
  
  // Réinitialiser le formulaire après soumission
  Object.keys(formData).forEach(key => {
    if (typeof formData[key] === 'boolean') {
      formData[key] = false
    } else {
      formData[key] = ''
    }
  })
}
</script>

<style scoped>
.registration-container {
  min-height: 90vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  position: relative;
  overflow: hidden;
}

.registration-form {
  width: 100%;
  max-width: 450px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 2rem;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  position: relative;
  z-index: 10;
}

.form-header {
  text-align: center;
  margin-bottom: 2rem;
  position: relative;
}

h1 {
  font-size: 1.8rem;
  font-weight: 700;
  color: #333;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: linear-gradient(45deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.header-decoration {
  display: flex;
  justify-content: center;
  gap: 10px;
}

.decoration-circle {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: linear-gradient(45deg, #667eea, #764ba2);
  opacity: 0.7;
}

.form-content {
  display: flex;
  flex-direction: column;
}

.form-group {
  margin-bottom: 1.8rem;
  position: relative;
}

.input-container {
  position: relative;
}

.form-input {
  width: 100%;
  padding: 1rem 0 0.5rem 0;
  border: none;
  border-bottom: 2px solid #e0e0e0;
  background: transparent;
  font-size: 1rem;
  transition: all 0.3s ease;
  outline: none;
}

.form-input:focus {
  border-bottom-color: #667eea;
}

.form-input:focus + .input-label,
.form-input:not(:placeholder-shown) + .input-label {
  top: -5px;
  font-size: 0.8rem;
  color: #667eea;
}

.input-label {
  position: absolute;
  top: 1rem;
  left: 0;
  font-size: 1rem;
  color: #999;
  transition: all 0.3s ease;
  pointer-events: none;
}

.input-underline {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(45deg, #667eea, #764ba2);
  transition: width 0.3s ease;
}

.form-input:focus ~ .input-underline {
  width: 100%;
}

.checkbox-group {
  margin-bottom: 1rem;
}

.custom-checkbox {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-size: 0.9rem;
  color: #555;
  transition: color 0.3s ease;
}

.custom-checkbox:hover {
  color: #667eea;
}

.custom-checkbox input {
  display: none;
}

.checkmark {
  width: 20px;
  height: 20px;
  border: 2px solid #ddd;
  border-radius: 4px;
  margin-right: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  position: relative;
}

.custom-checkbox input:checked + .checkmark {
  background: linear-gradient(45deg, #667eea, #764ba2);
  border-color: #667eea;
}

.checkmark:after {
  content: "";
  position: absolute;
  display: none;
  left: 6px;
  top: 2px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.custom-checkbox input:checked + .checkmark:after {
  display: block;
}

.register-btn {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(45deg, #667eea, #764ba2);
  color: white;
  border: none;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  text-transform: uppercase;
  margin-top: 1.5rem;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
  letter-spacing: 1px;
}

.register-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 7px 15px rgba(102, 126, 234, 0.4);
}

.register-btn:active {
  transform: translateY(0);
}

.btn-effect {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  transition: left 0.5s;
}

.register-btn:hover .btn-effect {
  left: 100%;
}

.design-credit {
  text-align: center;
  margin-top: 2rem;
  font-size: 0.8rem;
  color: #888;
}

.floating-elements {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  z-index: 1;
}

.floating-element {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  animation: float 15s infinite linear;
}

.el-1 {
  width: 80px;
  height: 80px;
  top: 10%;
  left: 10%;
  animation-delay: 0s;
}

.el-2 {
  width: 120px;
  height: 120px;
  top: 60%;
  right: 10%;
  animation-delay: -5s;
}

.el-3 {
  width: 60px;
  height: 60px;
  bottom: 20%;
  left: 20%;
  animation-delay: -10s;
}

@keyframes float {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(-1000px) rotate(720deg);
    opacity: 0;
  }
}

/* Responsive design */
@media (max-width: 768px) {
  .registration-form {
    padding: 1.5rem;
    max-width: 400px;
  }
  
  h1 {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .registration-form {
    padding: 1.2rem;
    max-width: 350px;
  }
  
  h1 {
    font-size: 1.3rem;
  }
  
  .form-input {
    padding: 0.8rem 0 0.4rem 0;
    font-size: 0.9rem;
  }
  
  .register-btn {
    padding: 0.8rem;
    font-size: 0.9rem;
  }
}

@media (max-width: 360px) {
  .registration-form {
    padding: 1rem;
    max-width: 300px;
  }
  
  h1 {
    font-size: 1.2rem;
  }
  
  .form-group {
    margin-bottom: 1.5rem;
  }
  
  .form-input {
    padding: 0.7rem 0 0.3rem 0;
  }
  
  .input-label {
    font-size: 0.9rem;
  }
  
  .custom-checkbox {
    font-size: 0.8rem;
  }
  
  .checkmark {
    width: 18px;
    height: 18px;
  }
}

@media (max-width: 300px) {
  .registration-form {
    padding: 0.8rem;
    max-width: 260px;
    border-radius: 15px;
  }
  
  h1 {
    font-size: 1.1rem;
    margin-bottom: 0.8rem;
  }
  
  .form-header {
    margin-bottom: 1.5rem;
  }
  
  .form-group {
    margin-bottom: 1.2rem;
  }
  
  .form-input {
    padding: 0.6rem 0 0.2rem 0;
    font-size: 0.85rem;
  }
  
  .input-label {
    font-size: 0.85rem;
  }
  
  .register-btn {
    padding: 0.7rem;
    font-size: 0.85rem;
  }
  
  .design-credit {
    font-size: 0.7rem;
  }
}
</style>