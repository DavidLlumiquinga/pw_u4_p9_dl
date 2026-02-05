<template>
  <div class="page">
    <div class="card">
      <div class="header">
        <h2>Actualizar Parcial (PATCH)</h2>
      </div>

      <div class="grid">
        <div class="field">
          <label>ID *</label>
          <input v-model.number="id" type="number" placeholder="Ej: 10" />
        </div>

        <div class="field">
          <label>Nombre</label>
          <input v-model="body.nombre" placeholder="Dejar vacío si no cambia" />
        </div>

        <div class="field">
          <label>Apellido</label>
          <input v-model="body.apellido" placeholder="Dejar vacío si no cambia" />
        </div>

        <div class="field">
          <label>Fecha Nacimiento</label>
          <input v-model="body.fechaNacimiento" placeholder="YYYY-MM-DDT00:00:00" />
        </div>

        <div class="field">
          <label>Provincia</label>
          <input v-model="body.provincia" placeholder="Dejar vacío si no cambia" />
        </div>

        <div class="field">
          <label>Género (opcional)</label>
          <select v-model="body.genero">
            <option value="">No cambiar</option>
            <option value="F">Femenino</option>
            <option value="M">Masculino</option>
            <option value="Otro">Otro</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button class="btn info" @click="patch">Actualizar Parcial</button>
        <button class="btn ghost" @click="limpiar">Limpiar</button>
      </div>

      <div v-if="mensaje" class="msg" :class="ok ? 'ok' : 'err'">{{ mensaje }}</div>

      <div v-if="actualizado" class="result">
        <span class="badge">Resultado</span>
        <p>
          <b>ID:</b> {{ actualizado.id }} <br />
          <b>Nombre:</b> {{ actualizado.nombre }} <br />
          <b>Apellido:</b> {{ actualizado.apellido }} <br />
          <b>Fecha:</b> {{ actualizado.fechaNacimiento }} <br />
          <b>Provincia:</b> {{ actualizado.provincia }} <br />
          <b>Género:</b> {{ actualizado.genero }}
        </p>

        <div v-if="actualizado.links && actualizado.links.length" class="links">
          <a v-for="(l, idx) in actualizado.links" :key="idx" :href="l.href" target="_blank" rel="noreferrer"
            class="chip">{{ l.rel }}</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { obtenerTokenFachada } from "@/client/Authorization";
import { actualizarParcialFachada } from "@/client/MatriculaClient.js";

export default {
  data() {
    return {
      id: null,
      body: {
        nombre: "",
        apellido: "",
        fechaNacimiento: "",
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
      this.body = {
        nombre: "",
        apellido: "",
        fechaNacimiento: "",
        provincia: "",
        genero: "",
      };
      this.actualizado = null;
      this.mensaje = "";
      this.ok = true;
    },

    async patch() {
      if (!this.id) {
        this.ok = false;
        this.mensaje = "Ingresa un ID válido";
        return;
      }

      const payload = {};

      if (this.body.nombre?.trim()) payload.nombre = this.body.nombre.trim();
      if (this.body.apellido?.trim()) payload.apellido = this.body.apellido.trim();
      if (this.body.fechaNacimiento?.trim()) payload.fechaNacimiento = this.body.fechaNacimiento.trim();
      if (this.body.provincia?.trim()) payload.provincia = this.body.provincia.trim();
      if (this.body.genero) payload.genero = this.body.genero;

      if (Object.keys(payload).length === 0) {
        this.ok = false;
        this.mensaje = "Escribe al menos un campo para actualizar";
        return;
      }

      try {
        const token = await obtenerTokenFachada();
        const resp = await actualizarParcialFachada(this.id, payload, token);
        this.actualizado = resp || null;

        this.ok = true;
        this.mensaje = "Actualización parcial correcta";
      } catch (e) {
        this.actualizado = null;
        this.ok = false;
        const status = e?.response?.status;
        this.mensaje =
          status === 404
            ? "No existe ese ID (404)"
            : "Error PATCH: " + (e?.response?.data?.message || e.message);
      }
    },
  },
};
</script>

<style scoped>
.page {
  padding: 20px;
  display: flex;
  justify-content: center;
  min-height: 100vh;
}

.card {
  width: 100%;
  max-width: 700px;
  background: white;
  padding: 30px;
  border: 1px solid #ddd;
}

.header h2 {
  margin: 0 0 30px 0;
  text-align: center;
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
  gap: 8px;
}

label {
  font-size: 14px;
  font-weight: 400;
  color: #000;
}

input,
select {
  padding: 10px;
  border: 1px solid #ddd;
  outline: none;
  background: white;
  font-size: 14px;
}

input:focus,
select:focus {
  border-color: #000;
}

.actions {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.btn {
  padding: 10px 20px;
  border: 1px solid #000;
  cursor: pointer;
  background: white;
  color: #000;
  font-size: 14px;
}

.btn:hover {
  background: #000;
  color: white;
}

.btn.info,
.btn.ghost {
  border: 1px solid #000;
  background: white;
  color: #000;
}

.btn.info:hover,
.btn.ghost:hover {
  background: #000;
  color: white;
}

.msg {
  margin: 20px auto 0;
  max-width: 600px;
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
  padding-top: 20px;
  border-top: 1px solid #ddd;
  background: #f9f9f9;
  padding: 15px;
  border: 1px solid #ddd;
}

.badge {
  display: inline-block;
  border: 1px solid #000;
  background: white;
  color: #000;
  padding: 4px 10px;
  font-size: 12px;
  margin-bottom: 8px;
}

.links {
  margin-top: 15px;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
}

.chip {
  text-decoration: none;
  padding: 6px 12px;
  border: 1px solid #000;
  background: white;
  color: #000;
  font-size: 12px;
}

.chip:hover {
  background: #000;
  color: white;
}
</style>
