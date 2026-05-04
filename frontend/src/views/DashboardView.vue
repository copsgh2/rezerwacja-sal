<template>
  <div>
    <!-- WŁASNY MODAL DO USUWANIA -->
    <div v-if="deleteId" class="modal-backdrop fade show" style="opacity: 0.5;"></div>
    <div v-if="deleteId" class="modal fade show d-block" tabindex="-1">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content rounded-4 border-0 shadow-lg">
          <div class="modal-header border-0 pb-0 text-center w-100 d-block mt-3">
            <h5 class="modal-title fw-bold text-danger">Potwierdź usunięcie</h5>
          </div>
          <div class="modal-body text-center px-4">
            <p class="text-muted">Czy na pewno chcesz trwale usunąć tę rezerwację? Tej operacji nie można cofnąć.</p>
          </div>
          <div class="modal-footer border-0 justify-content-center pb-4 pt-0 gap-2">
            <button type="button" class="btn btn-light rounded-pill px-4 fw-bold" @click="cancelDelete">Anuluj</button>
            <button type="button" class="btn btn-danger rounded-pill px-4 fw-bold" @click="executeDelete" :disabled="isLoading">
              <span v-if="isLoading" class="spinner-border spinner-border-sm me-2"></span>
              Tak, usuń
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- GŁÓWNY WIDOK -->
    <div class="row g-4 mt-2">
      <!-- LEWA KOLUMNA: FORMULARZ -->
      <div class="col-lg-4">
        <div v-if="isLoggedIn" class="card shadow-sm border-0 rounded-4 p-4 bg-white">
          <h4 class="fw-bold mb-4 text-dark">{{ editId ? 'Edytuj rezerwację' : 'Zarezerwuj salę' }}</h4>
          
          <form @submit.prevent="save">
            <div class="mb-3">
              <label class="form-label text-muted fw-semibold small text-uppercase">Wybierz salę</label>
              <select v-model="f.room_id" @change="calc" class="form-select form-select-lg bg-light border-0" required>
                <option value="" disabled>-- Wybierz z listy --</option>
                <option v-for="r in rooms" :key="r.id" :value="r.id">{{r.name}}</option>
              </select>
            </div>
            
            <div class="row">
              <div class="col-6 mb-3">
                <label class="form-label text-muted fw-semibold small text-uppercase">Rozpoczęcie</label>
                <input v-model="f.start_time" @change="calc" type="datetime-local" class="form-control bg-light border-0" required>
              </div>
              <div class="col-6 mb-3">
                <label class="form-label text-muted fw-semibold small text-uppercase">Zakończenie</label>
                <input v-model="f.end_time" @change="calc" type="datetime-local" class="form-control bg-light border-0" required>
              </div>
            </div>

            <div v-if="price > 0" class="d-flex justify-content-between align-items-center bg-light p-3 rounded-3 mb-4 mt-2">
              <span class="text-muted fw-semibold">Szacowany koszt:</span>
              <span class="text-primary fw-bolder fs-5">{{price}} zł</span>
            </div>
            
            <button class="btn btn-primary w-100 rounded-pill fw-bold py-2 shadow-sm" :disabled="price <= 0 || isLoading">
              <span v-if="isLoading" class="spinner-border spinner-border-sm me-2"></span>
              {{ editId ? 'ZAPISZ ZMIANY' : 'POTWIERDŹ REZERWACJĘ' }}
            </button>
            
            <button v-if="editId" type="button" @click="cancelEdit" class="btn btn-light text-secondary w-100 rounded-pill mt-2 fw-bold py-2">
              Anuluj edycję
            </button>
          </form>

          <div v-if="msg" class="alert mt-4 mb-0 py-2 text-center rounded-3 fw-semibold small" :class="isErr ? 'alert-danger':'alert-success'">
            {{msg}}
          </div>
        </div>

        <div v-else class="card shadow-sm border-0 rounded-4 p-5 text-center bg-white">
          <div class="mb-4 text-info opacity-75">
            <svg xmlns="http://www.w3.org/2000/svg" width="64" height="64" fill="currentColor" viewBox="0 0 16 16">
              <path d="M8 1a2 2 0 0 1 2 2v4H6V3a2 2 0 0 1 2-2m3 6V3a3 3 0 0 0-6 0v4a2 2 0 0 0-2 2v5a2 2 0 0 0 2 2h6a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2"/>
            </svg>
          </div>
          <h5 class="fw-bold text-dark">Dostęp zastrzeżony</h5>
          <p class="text-muted small mb-4">Zaloguj się, aby uzyskać dostęp do panelu rezerwacji sal i zarządzać swoimi spotkaniami.</p>
          <router-link to="/login" class="btn btn-primary w-100 rounded-pill fw-bold shadow-sm">Przejdź do logowania</router-link>
        </div>
      </div>

      <!-- PRAWA KOLUMNA: TABELA -->
      <div class="col-lg-8">
        <div class="card shadow-sm border-0 rounded-4 p-4 bg-white h-100">
          <div class="d-flex justify-content-between align-items-center mb-4">
            <h4 class="fw-bold text-dark mb-0">Harmonogram sal</h4>
            <span class="badge bg-primary rounded-pill px-3 py-2 fw-semibold shadow-sm">{{ list.length }} rezerwacji</span>
          </div>
          
          <div class="table-responsive">
            <table class="table table-borderless align-middle mb-0">
              <thead class="bg-light text-muted small text-uppercase fw-bold">
                <tr>
                  <th class="rounded-start-3 py-3 ps-4">Sala</th>
                  <th class="py-3">Termin rezerwacji</th>
                  <th class="py-3">Koszt</th>
                  <th v-if="isLoggedIn" class="rounded-end-3 py-3 text-end pe-4">Akcje</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="res in list" :key="res.id" class="border-bottom" style="transition: background 0.2s;">
                  <td class="ps-4 py-3">
                    <span class="fw-bold text-dark">{{res.room_name}}</span>
                  </td>
                  <td>
                    <div class="d-flex flex-column">
                      <span class="text-dark fw-semibold small">{{fmtDate(res.start_time)}}</span>
                      <span class="text-muted small" style="font-size: 0.8rem;">{{fmtTime(res.start_time)}} - {{fmtTime(res.end_time)}}</span>
                    </div>
                  </td>
                  <td>
                    <span class="badge bg-success bg-opacity-10 text-success px-2 py-1 rounded-3 fw-bold">{{res.total_price}} zł</span>
                  </td>
                  <td v-if="isLoggedIn" class="text-end pe-4">
                    <!-- SPRAWDZANIE WŁAŚCICIELA -->
                    <div v-if="res.user_id === currentUserId" class="btn-group shadow-sm rounded-pill">
                      <button @click="editReservation(res.id)" class="btn btn-sm btn-light text-primary border-end px-3">Edytuj</button>
                      <button @click="confirmDeleteReq(res.id)" class="btn btn-sm btn-light text-danger px-3">Usuń</button>
                    </div>
                    <div v-else>
                      <span class="badge bg-secondary bg-opacity-10 text-secondary border px-2 py-1 rounded-3">Cudza rezerwacja</span>
                    </div>
                  </td>
                </tr>
                
                <!-- PUSTY STAN -->
                <tr v-if="list.length === 0">
                  <td colspan="4" class="text-center py-5">
                    <div class="opacity-50 mb-3">
                      <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" fill="currentColor" class="text-muted" viewBox="0 0 16 16">
                        <path fill-rule="evenodd" d="M8 10a.5.5 0 0 0 .5-.5V3.707l2.146 2.147a.5.5 0 0 0 .708-.708l-3-3a.5.5 0 0 0-.708 0l-3 3a.5.5 0 1 0 .708.708L7.5 3.707V9.5a.5.5 0 0 0 .5.5zm-7 2.5a.5.5 0 0 1 .5-.5h13a.5.5 0 0 1 0 1h-13a.5.5 0 0 1-.5-.5z"/>
                      </svg>
                    </div>
                    <p class="text-muted fw-semibold mb-0">Obecnie brak jakichkolwiek rezerwacji w systemie.</p>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const f = ref({ room_id: '', start_time: '', end_time: '' });
const rooms = ref([]); 
const list = ref([]); 
const price = ref(0); 
const msg = ref(''); 
const isErr = ref(false);
const editId = ref(null); 
const isLoading = ref(false);

const isLoggedIn = ref(false);
const currentUserId = ref(null); // NOWE: Przechowuje ID aktualnie zalogowanego użytkownika

// Logika własnego Modala do usuwania
const deleteId = ref(null);
const confirmDeleteReq = (id) => { deleteId.value = id; };
const cancelDelete = () => { deleteId.value = null; };

const toLocalDatetime = (dateStr) => {
  const d = new Date(dateStr);
  d.setMinutes(d.getMinutes() - d.getTimezoneOffset());
  return d.toISOString().slice(0, 16);
};

const load = async () => {
  const rRes = await fetch('http://localhost:3000/api/rooms'); rooms.value = await rRes.json();
  const lRes = await fetch('http://localhost:3000/api/all-reservations'); list.value = await lRes.json();
};

const calc = () => {
  const s = new Date(f.value.start_time); const e = new Date(f.value.end_time);
  const room = rooms.value.find(x => x.id === f.value.room_id);
  if (e > s && room) price.value = Math.ceil((e - s) / 3600000) * room.price_per_hour;
  else price.value = 0;
};

const handleLogout = () => {
  localStorage.removeItem('token');
  isLoggedIn.value = false;
  currentUserId.value = null;
  window.location.reload();
};

// NOWE: Funkcja odkodowująca token, aby wyciągnąć ID użytkownika
const checkAuth = () => {
  const token = localStorage.getItem('token');
  if (token) {
    isLoggedIn.value = true;
    try {
      // Wyciągnięcie ID z payloadu JWT
      currentUserId.value = JSON.parse(atob(token.split('.')[1])).id;
    } catch (e) { currentUserId.value = null; }
  } else {
    isLoggedIn.value = false;
    currentUserId.value = null;
  }
};

const editReservation = async (id) => {
  msg.value = '';
  const res = await fetch(`http://localhost:3000/api/reservations/${id}`);
  const data = await res.json();
  
  if (res.ok) {
    editId.value = data.id;
    f.value.room_id = data.room_id;
    f.value.start_time = toLocalDatetime(data.start_time);
    f.value.end_time = toLocalDatetime(data.end_time);
    calc(); 
    window.scrollTo({ top: 0, behavior: 'smooth' }); 
  }
};

const cancelEdit = () => {
  editId.value = null;
  f.value = { room_id: '', start_time: '', end_time: '' };
  price.value = 0;
  msg.value = '';
};

const save = async () => {
  if(!isLoggedIn.value) return;
  isLoading.value = true; 
  
  const url = editId.value ? `http://localhost:3000/api/reservations/${editId.value}` : 'http://localhost:3000/api/reservations';
  const method = editId.value ? 'PUT' : 'POST';

  try {
    const res = await fetch(url, {
      method: method,
      headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${localStorage.getItem('token')}` },
      body: JSON.stringify({ ...f.value, total_price: price.value })
    });
    
    if (res.status === 401 || res.status === 403) return handleLogout(); 
    
    const data = await res.json();
    msg.value = data.message;
    isErr.value = !res.ok;
    
    if (res.ok) { 
      await load(); 
      cancelEdit(); 
    }
  } finally {
    isLoading.value = false; 
  }
};

const executeDelete = async () => {
  if(!isLoggedIn.value || !deleteId.value) return;
  isLoading.value = true;
  
  try {
    const res = await fetch(`http://localhost:3000/api/reservations/${deleteId.value}`, {
      method: 'DELETE', headers: { 'Authorization': `Bearer ${localStorage.getItem('token')}` }
    });
    
    if (res.status === 401 || res.status === 403) return handleLogout();
    await load();
  } finally {
    isLoading.value = false;
    deleteId.value = null; 
  }
};

const fmtDate = (d) => new Date(d).toLocaleDateString('pl-PL', { day: 'numeric', month: 'long', year: 'numeric' });
const fmtTime = (d) => new Date(d).toLocaleTimeString('pl-PL', { hour: '2-digit', minute: '2-digit' });

onMounted(() => {
  checkAuth();
  load();
});
</script>

<style scoped>
.form-control:focus, .form-select:focus {
  box-shadow: none;
  border: 1px solid #0dcaf0 !important;
  background-color: #fff !important;
}
.table-hover tbody tr:hover {
  background-color: #f8fafc;
}
.modal-backdrop {
  background-color: #0f172a;
}
</style>