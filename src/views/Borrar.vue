<template>
  <div class="page">
    <div class="card">
      <div class="header">
        <h2>Borrar Estudiante</h2>
      </div>

      <div class="form">
        <div class="field">
          <label>ID *</label>
          <input v-model.number="id" type="number" placeholder="Ej: 10" />
        </div>
      </div>

      <div class="actions">
        <button class="btn" @click="confirmar = true" :disabled="!id">Borrar</button>
        <button class="btn" @click="limpiar">Limpiar</button>
      </div>

      <div v-if="mensaje" class="msg">{{ mensaje }}</div>

      <div v-if="confirmar" class="confirm">
        <p>¿Seguro que deseas borrar el estudiante con ID <b>{{ id }}</b>?</p>
        <div class="confirm-actions">
          <button class="btn" @click="borrar">Sí, borrar</button>
          <button class="btn" @click="confirmar = false">Cancelar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { obtenerTokenFachada } from "@/client/Authorization";
import { borrarFachada } from "@/client/MatriculaClient.js";

export default {
  data() {
    return {
      id: null,
      mensaje: "",
      ok: true,
      confirmar: false,
    };
  },
  methods: {
    limpiar() {
      this.id = null;
      this.mensaje = "";
      this.ok = true;
      this.confirmar = false;
    },

    async borrar() {
      if (!this.id) {
        this.ok = false;
        this.mensaje = "Ingresa un ID válido";
        return;
      }

      try {
        const token = await obtenerTokenFachada();
        await borrarFachada(this.id, token);
        this.ok = true;
        this.mensaje = `Estudiante con ID ${this.id} eliminado correctamente`;
        this.confirmar = false;
      } catch (e) {
        this.ok = false;
        this.confirmar = false;

        const status = e?.response?.status;
        this.mensaje =
          status === 404
            ? "No existe un estudiante con ese ID"
            : "Error al borrar: " +
            (e?.response?.data?.message || e.message);
      }
    },
  },
};
</script>

<style scoped>
.page {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
}

.card {
  background: white;
  border: 1px solid #ddd;
  padding: 30px;
  width: 100%;
  max-width: 400px;
}

.header h2 {
  text-align: center;
  color: #000;
  font-weight: 400;
  margin: 0 0 30px 0;
}

.form {
  margin-bottom: 20px;
}

.field label {
  display: block;
  margin-bottom: 8px;
  color: #000;
  font-weight: 400;
}

.field input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  font-size: 14px;
  box-sizing: border-box;
}

.field input:focus {
  outline: none;
  border-color: #000;
}

.actions {
  display: flex;
  gap: 10px;
}

.btn {
  flex: 1;
  padding: 10px;
  border: 1px solid #000;
  background: white;
  color: #000;
  cursor: pointer;
  font-size: 14px;
}

.btn:hover {
  background: #000;
  color: white;
}

.btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.btn:disabled:hover {
  background: white;
  color: #000;
}

.msg {
  margin-top: 20px;
  padding: 10px;
  text-align: center;
  border: 1px solid #ddd;
  background: #f9f9f9;
}

.confirm {
  margin-top: 20px;
  padding: 20px;
  border: 1px solid #ddd;
  background: #f9f9f9;
}

.confirm p {
  margin: 0 0 15px 0;
  text-align: center;
}

.confirm-actions {
  display: flex;
  gap: 10px;
}
</style>
