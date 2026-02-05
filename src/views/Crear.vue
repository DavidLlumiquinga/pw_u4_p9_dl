<template>
  <div class="page">
    <div class="card">
      <div class="header">
        <h2>Crear Estudiante</h2>
      </div>

      <div class="form">
        <div class="field">
          <label>Nombre</label>
          <input v-model.trim="body.nombre" placeholder="Ej: Marielena" />
        </div>

        <div class="field">
          <label>Apellido</label>
          <input v-model.trim="body.apellido" placeholder="Ej: González" />
        </div>

        <div class="field">
          <label>Fecha Nacimiento (YYYY-MM-DDTHH:mm:ss)</label>
          <input v-model.trim="body.fechaNacimiento" placeholder="2004-01-01T00:00:00" />
          <small class="hint">Ej: 2004-01-01T00:00:00</small>
        </div>

        <div class="field">
          <label>Provincia</label>
          <input v-model.trim="body.provincia" placeholder="Ej: Pichincha" />
        </div>

        <div class="field">
          <label>Género</label>
          <select v-model="body.genero">
            <option disabled value="">Seleccione...</option>
            <option value="F">F</option>
            <option value="M">M</option>
            <option value="Otro">Otro</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button class="btn success" @click="crear">Crear</button>
        <button class="btn" @click="limpiar">Limpiar</button>
      </div>

      <div v-if="mensaje" class="msg" :class="ok ? 'ok' : 'err'">{{ mensaje }}</div>

      <div v-if="creado" class="created">
        <div class="est-head">
          <span class="badge">ID {{ creado.id }}</span>
          <span class="name">{{ creado.nombre }} {{ creado.apellido }}</span>
        </div>

        <div class="mini-form">
          <div class="box">
            <label>Fecha</label>
            <div class="value">{{ creado.fechaNacimiento || "-" }}</div>
          </div>
          <div class="box">
            <label>Provincia</label>
            <div class="value">{{ creado.provincia || "-" }}</div>
          </div>
          <div class="box">
            <label>Género</label>
            <div class="value">{{ creado.genero || "-" }}</div>
          </div>
        </div>

        <div v-if="creado.links && creado.links.length" class="links">
          <a v-for="(l, idx) in creado.links" :key="idx" :href="l.href" target="_blank" rel="noreferrer" class="chip">{{
            l.rel }}</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { obtenerTokenFachada } from "@/client/Authorization";
import { guardarFachada } from "@/client/MatriculaClient.js";

export default {
  data() {
    return {
      body: {
        nombre: "",
        apellido: "",
        fechaNacimiento: "2000-01-01T00:00:00",
        provincia: "",
        genero: "",
      },
      creado: null,
      mensaje: "",
      ok: true,
    };
  },
  methods: {
    limpiar() {
      this.body = {
        nombre: "",
        apellido: "",
        fechaNacimiento: "2000-01-01T00:00:00",
        provincia: "",
        genero: "",
      };
      this.creado = null;
      this.mensaje = "";
      this.ok = true;
    },

    validar() {
      if (!this.body.nombre) return "El nombre es obligatorio";
      if (!this.body.apellido) return "El apellido es obligatorio";
      if (!this.body.fechaNacimiento) return "La fechaNacimiento es obligatoria";
      if (!this.body.genero) return "El género es obligatorio";
      if (!this.body.provincia) return "La provincia es obligatoria";
      return null;
    },

    async crear() {
      const error = this.validar();
      if (error) {
        this.ok = false;
        this.mensaje = error;
        return;
      }

      try {
        const token = await obtenerTokenFachada();
        const resp = await guardarFachada(this.body, token);
        this.creado = resp || null;

        this.ok = true;
        this.mensaje = `Creado correctamente (id: ${resp?.id ?? "ok"})`;
      } catch (e) {
        this.creado = null;
        this.ok = false;
        this.mensaje =
          "Error al crear: " + (e?.response?.data?.message || e.message);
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

.form {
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

.hint {
  color: #666;
  font-size: 12px;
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
  font-size: 14px;
  background: white;
  color: #000;
}

.btn:hover {
  background: #000;
  color: white;
}

.btn.success {
  border: 1px solid #000;
  background: white;
  color: #000;
}

.btn.success:hover {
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

.created {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #ddd;
}

.est-head {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  margin-bottom: 15px;
}

.badge {
  padding: 5px 10px;
  border: 1px solid #000;
  background: white;
  color: #000;
  font-size: 12px;
}

.name {
  font-weight: 400;
  color: #000;
  font-size: 18px;
}

.mini-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 10px;
  margin: 0 auto;
}

.box label {
  font-size: 12px;
  font-weight: 400;
  color: #000;
}

.value {
  margin-top: 5px;
  padding: 8px 10px;
  border: 1px solid #ddd;
  background: #f9f9f9;
  color: #000;
  font-size: 14px;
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
