<template>
  <div class="registration-container">
    <div class="registration-card">
      <div class="card-header">
        <!-- <div class="currency-icon">💷</div> -->
        <h1>S'inscrire</h1>
        <p class="subtitle">Entrer vos données personnelles</p>
        <div class="divider"></div>
      </div>
      
      <form @submit.prevent="handleSubmit" class="registration-form">
        <div class="form-section">
          <h2>- Nom</h2>
          <div class="input-group">
            <div class="input-field">
              <input 
                type="text" 
                v-model="formData.fullName" 
                required
                class="modern-input"
              >
              <span class="input-highlight"></span>
            </div>
          </div>
        </div>
        
        <div class="form-grid">
          <div class="input-group">
            <label>- Email</label>
            <div class="input-field">
              <input 
                type="email" 
                v-model="formData.email" 
                required
                class="modern-input"
              >
              <span class="input-highlight"></span>
            </div>
          </div>
          
          <div class="input-group">
            <label>- Adresse</label>
            <div class="input-field">
              <input 
                type="text" 
                v-model="formData.address" 
                required
                class="modern-input"
              >
              <span class="input-highlight"></span>
            </div>
          </div>
          
          <div class="input-group">
            <label>- Téléphone</label>
            <div class="input-field">
              <input 
                type="tel" 
                v-model="formData.phone" 
                required
                class="modern-input"
              >
              <span class="input-highlight"></span>
            </div>
          </div>
        </div>
        
        <div class="checkbox-section">
          <label class="modern-checkbox">
            <input 
              type="checkbox" 
              v-model="formData.agreeTerms"
            >
            <span class="checkmark"></span>
            <span class="checkbox-text">Se souvenir</span>
          </label>
        </div>
        
        <button type="submit" class="submit-btn">
          <span>Inscription</span>
          <div class="btn-arrow">→</div>
        </button>
      </form>
      
      <!-- <div class="card-footer">
        <p class="footer-text">LOREM IPSUM DOLOR SIT AMET</p>
        <p class="design-credit">designed by 💷 freepik</p>
      </div> -->
    </div>
  </div>
</template>

<script setup>
// Réactivité du formulaire
const formData = reactive({
  fullName: '',
  email: '',
  address: '',
  phone: '',
  agreeTerms: false
})

// Gestion de la soumission du formulaire
const handleSubmit = () => {
  if (!formData.agreeTerms) {
    alert('Please agree to the terms')
    return
  }
  
  console.log('Form submitted:', formData)
  
  // Réinitialiser le formulaire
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
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Segoe UI', system-ui, sans-serif;
}

.registration-card {
  width: 100%;
  max-width: 500px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.card-header {
  background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%);
  color: white;
  padding: 2.5rem 2rem 2rem;
  text-align: center;
  position: relative;
}

.currency-icon {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  display: block;
}

h1 {
  font-size: 2.2rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  letter-spacing: -0.5px;
}

.subtitle {
  font-size: 1rem;
  opacity: 0.9;
  margin-bottom: 1.5rem;
  font-weight: 300;
}

.divider {
  width: 60px;
  height: 3px;
  background: rgba(255, 255, 255, 0.5);
  margin: 0 auto;
  border-radius: 2px;
}

.registration-form {
  padding: 2rem;
}

.form-section h2 {
  font-size: 1.1rem;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.form-grid {
  display: grid;
  gap: 1.5rem;
  margin: 2rem 0;
}

.input-group label {
  display: block;
  font-weight: 600;
  color: #34495e;
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
}

.input-field {
  position: relative;
  margin-bottom: 0.5rem;
}

.modern-input {
  width: 100%;
  padding: 1rem 0;
  border: none;
  border-bottom: 2px solid #e0e0e0;
  background: transparent;
  font-size: 1rem;
  transition: all 0.3s ease;
  outline: none;
  color: #2c3e50;
}

.modern-input:focus {
  border-bottom-color: transparent;
}

.input-highlight {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(135deg, #3498db, #2c3e50);
  transition: width 0.3s ease;
}

.modern-input:focus ~ .input-highlight {
  width: 100%;
}

.checkbox-section {
  margin: 2rem 0;
  padding: 1rem 0;
}

.modern-checkbox {
  display: flex;
  align-items: center;
  cursor: pointer;
  color: #2c3e50;
  transition: color 0.3s ease;
}

.modern-checkbox:hover {
  color: #3498db;
}

.modern-checkbox input {
  display: none;
}

.checkmark {
  width: 22px;
  height: 22px;
  border: 2px solid #bdc3c7;
  border-radius: 4px;
  margin-right: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  position: relative;
}

.modern-checkbox input:checked + .checkmark {
  background: #3498db;
  border-color: #3498db;
}

.checkmark:after {
  content: "";
  position: absolute;
  display: none;
  left: 7px;
  top: 3px;
  width: 4px;
  height: 9px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.modern-checkbox input:checked + .checkmark:after {
  display: block;
}

.checkbox-text {
  font-size: 0.95rem;
  font-weight: 500;
}

.submit-btn {
  width: 100%;
  padding: 1.2rem;
  background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: space-between;
  transition: all 0.3s ease;
  margin-top: 1rem;
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(52, 152, 219, 0.4);
}

.submit-btn:active {
  transform: translateY(0);
}

.btn-arrow {
  font-size: 1.3rem;
  transition: transform 0.3s ease;
}

.submit-btn:hover .btn-arrow {
  transform: translateX(3px);
}

.card-footer {
  background: #f8f9fa;
  padding: 1.5rem 2rem;
  text-align: center;
  border-top: 1px solid #e9ecef;
}

.footer-text {
  font-size: 0.9rem;
  color: #7f8c8d;
  font-weight: 600;
  margin-bottom: 0.5rem;
  letter-spacing: 0.5px;
}

.design-credit {
  font-size: 0.8rem;
  color: #95a5a6;
  margin: 0;
}

/* Responsive design */
@media (max-width: 768px) {
  .registration-card {
    max-width: 450px;
  }
  
  .card-header {
    padding: 2rem 1.5rem 1.5rem;
  }
  
  h1 {
    font-size: 2rem;
  }
  
  .registration-form {
    padding: 1.5rem;
  }
}

@media (max-width: 480px) {
  .registration-card {
    max-width: 400px;
    border-radius: 10px;
  }
  
  .card-header {
    padding: 1.5rem 1rem 1rem;
  }
  
  h1 {
    font-size: 1.8rem;
  }
  
  .currency-icon {
    font-size: 2rem;
  }
  
  .registration-form {
    padding: 1.2rem;
  }
  
  .form-grid {
    gap: 1.2rem;
    margin: 1.5rem 0;
  }
  
  .modern-input {
    padding: 0.8rem 0;
    font-size: 0.95rem;
  }
  
  .submit-btn {
    padding: 1rem;
    font-size: 1rem;
  }
}

@media (max-width: 360px) {
  .registration-card {
    max-width: 320px;
  }
  
  .card-header {
    padding: 1.2rem 0.8rem 0.8rem;
  }
  
  h1 {
    font-size: 1.6rem;
  }
  
  .subtitle {
    font-size: 0.9rem;
  }
  
  .registration-form {
    padding: 1rem;
  }
  
  .form-section h2 {
    font-size: 1rem;
  }
  
  .input-group label {
    font-size: 0.9rem;
  }
  
  .modern-input {
    padding: 0.7rem 0;
    font-size: 0.9rem;
  }
  
  .checkbox-text {
    font-size: 0.9rem;
  }
  
  .submit-btn {
    padding: 0.9rem;
    font-size: 0.95rem;
  }
}

@media (max-width: 300px) {
  .registration-container {
    padding: 0.5rem;
  }
  
  .registration-card {
    max-width: 280px;
    border-radius: 8px;
  }
  
  .card-header {
    padding: 1rem 0.6rem 0.6rem;
  }
  
  h1 {
    font-size: 1.4rem;
  }
  
  .currency-icon {
    font-size: 1.8rem;
  }
  
  .subtitle {
    font-size: 0.85rem;
  }
  
  .registration-form {
    padding: 0.8rem;
  }
  
  .form-grid {
    gap: 1rem;
    margin: 1.2rem 0;
  }
  
  .modern-input {
    padding: 0.6rem 0;
    font-size: 0.85rem;
  }
  
  .checkmark {
    width: 20px;
    height: 20px;
    margin-right: 10px;
  }
  
  .checkbox-text {
    font-size: 0.85rem;
  }
  
  .submit-btn {
    padding: 0.8rem;
    font-size: 0.9rem;
  }
  
  .card-footer {
    padding: 1rem 0.8rem;
  }
  
  .footer-text {
    font-size: 0.8rem;
  }
  
  .design-credit {
    font-size: 0.75rem;
  }
}

/* Animation d'entrée */
.registration-card {
  animation: cardEntrance 0.6s ease-out;
}

@keyframes cardEntrance {
  from {
    opacity: 0;
    transform: translateY(30px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
</style>