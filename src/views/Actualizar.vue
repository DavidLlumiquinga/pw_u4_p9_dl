<template>
  <div class="container">
    <div class="card">
      <h2 class="h2">Actualizar Estudiante</h2>

      <div class="grid">
        <div class="field">
          <label>ID *</label>
          <input v-model.number="id" type="number" placeholder="Ej: 10" />
        </div>

        <div class="field">
          <label>Nombre</label>
          <input v-model="body.nombre" placeholder="Ej: Marielena" />
        </div>

        <div class="field">
          <label>Apellido</label>
          <input v-model="body.apellido" placeholder="Ej: González" />
        </div>

        <div class="field">
          <label>Fecha Nacimiento</label>
          <input v-model="body.fechaNacimiento" placeholder="2004-01-01T00:00:00" />
        </div>

        <div class="field">
          <label>Provincia</label>
          <input v-model="body.provincia" placeholder="Ej: Esmeraldas" />
        </div>

        <div class="field">
          <label>Género</label>
          <select v-model="body.genero">
            <option value="">Seleccione</option>
            <option value="F">Femenino</option>
            <option value="M">Masculino</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button class="btn btn-warning" @click="actualizar">Actualizar</button>
        <button class="btn btn-ghost" @click="limpiar">Limpiar</button>
      </div>

      <div v-if="mensaje" class="msg" :class="ok ? 'ok' : 'err'">{{ mensaje }}</div>

      <div v-if="actualizado" class="result">
        <span class="badge">Estudiante actualizado</span>
        <p>
          <b>ID:</b> {{ actualizado.id }} <br />
          <b>Nombre:</b> {{ actualizado.nombre }} <br />
          <b>Apellido:</b> {{ actualizado.apellido }} <br />
          <b>Provincia:</b> {{ actualizado.provincia }} <br />
          <b>Género:</b> {{ actualizado.genero }} <br />
          <b>Fecha:</b> {{ actualizado.fechaNacimiento }}
        </p>
      </div>
    </div>
  </div>
</template>

<script>
import { obtenerTokenFachada } from "@/client/Authorization";
import { actualizarFachada } from "@/client/MatriculaClient.js";

export default {
  data() {
    return {
      id: null,
      body: {
        nombre: "",
        apellido: "",
        fechaNacimiento: "2000-01-01T00:00:00",
        provincia: "",
        genero: "",
      },
      actualizado: null,
      mensaje: "",
      ok: true,
    };
  },
  methods: {
    limpiar() {
      this.id = null;
      this.body = {
        nombre: "",
        apellido: "",
        fechaNacimiento: "2000-01-01T00:00:00",
        provincia: "",
        genero: "",
      };
      this.actualizado = null;
      this.mensaje = "";
    },

    async actualizar() {
      if (!this.id) {
        this.ok = false;
        this.mensaje = "Debes ingresar un ID válido";
        return;
      }

      try {
        const token = await obtenerTokenFachada();
        const resp = await actualizarFachada(this.id, this.body, token);
        this.actualizado = resp;
        this.ok = true;
        this.mensaje = `Estudiante con ID ${resp.id} actualizado correctamente`;
      } catch (e) {
        this.actualizado = null;
        this.ok = false;
        const status = e?.response?.status;
        this.mensaje =
          status === 404
            ? "No existe un estudiante con ese ID"
            : "Error al actualizar: " +
            (e?.response?.data?.message || e.message);
      }
    },
  },
};
</script>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  padding: 20px;
  min-height: 100vh;
}

.card {
  width: 100%;
  max-width: 700px;
  background: white;
  padding: 30px;
  border: 1px solid #ddd;
}

.h2 {
  text-align: center;
  margin-bottom: 30px;
  color: #000;
  font-weight: 400;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 20px;
}

.field {
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 400;
  margin-bottom: 8px;
  color: #000;
}

input,
select {
  padding: 10px;
  border: 1px solid #ddd;
  font-size: 14px;
}

input:focus,
select:focus {
  border-color: #000;
  outline: none;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 10px;
}

.btn {
  padding: 10px 20px;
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

.btn-warning,
.btn-ghost {
  padding: 10px 20px;
  border: 1px solid #000;
  background: white;
  color: #000;
  cursor: pointer;
  font-size: 14px;
}

.btn-warning:hover,
.btn-ghost:hover {
  background: #000;
  color: white;
}

.msg {
  margin-top: 20px;
  padding: 10px;
  text-align: center;
  border: 1px solid #ddd;
  background: #f9f9f9;
}

.msg.ok,
.msg.err {
  border: 1px solid #ddd;
  background: #f9f9f9;
  color: #000;
}

.result {
  margin-top: 20px;
  padding: 15px;
  border: 1px solid #ddd;
  background: #f9f9f9;
}

.badge {
  display: inline-block;
  border: 1px solid #000;
  padding: 4px 10px;
  font-size: 12px;
  margin-bottom: 8px;
  background: white;
}
</style>
