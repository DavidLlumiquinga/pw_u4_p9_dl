<template>
  <div class="page">
    <div class="card">
      <div class="header">
        <h2>Consultar Estudiante por ID</h2>
      </div>

      <div class="row">
        <div class="field">
          <label>ID</label>
          <input v-model.number="id" type="number" placeholder="Ej: 4" />
        </div>

        <div class="actions">
          <button class="btn primary" @click="consultar">Consultar</button>
          <button class="btn" @click="limpiar">Limpiar</button>
        </div>
      </div>

      <div v-if="mensaje" class="msg" :class="ok ? 'ok' : 'err'">{{ mensaje }}</div>

      <div v-if="estudiante" class="result">
        <div class="est-head">
          <span class="badge">ID {{ estudiante.id }}</span>
          <span class="name">{{ estudiante.nombre }} {{ estudiante.apellido }}</span>
        </div>

        <div class="form">
          <div class="fieldbox">
            <label>Nombre</label>
            <div class="value">{{ estudiante.nombre || "-" }}</div>
          </div>

          <div class="fieldbox">
            <label>Apellido</label>
            <div class="value">{{ estudiante.apellido || "-" }}</div>
          </div>

          <div class="fieldbox">
            <label>Fecha Nacimiento</label>
            <div class="value">{{ estudiante.fechaNacimiento || "-" }}</div>
          </div>

          <div class="fieldbox" v-if="estudiante.genero !== undefined">
            <label>Género</label>
            <div class="value">{{ estudiante.genero || "-" }}</div>
          </div>

          <div class="fieldbox" v-if="estudiante.provincia !== undefined">
            <label>Provincia</label>
            <div class="value">{{ estudiante.provincia || "-" }}</div>
          </div>
        </div>

        <div class="links" v-if="estudiante.links && estudiante.links.length">
          <a v-for="(l, idx) in estudiante.links" :key="idx" class="chip" :href="l.href" target="_blank"
            rel="noreferrer">{{ l.rel }}</a>
          <button v-if="linkHijos" class="chip-btn" @click="cargarHijos">Ver hijos</button>
        </div>

        <div v-if="hijosCargados" class="hijos">
          <div class="hijos-head">
            <h3>Hijos</h3>
            <button class="btn small" @click="hijos = []; hijosCargados = false">Ocultar</button>
          </div>

          <p v-if="hijos.length === 0" class="hint">
            No hay hijos para este estudiante (o el endpoint devolvió vacío).
          </p>

          <div v-else class="hijos-grid">
            <div v-for="(h, i) in hijos" :key="i" class="hijo-card">
              <div class="hijo-title">
                <span class="badge gray">#{{ i + 1 }}</span>
                <span class="name2">{{ h.nombre || "Sin nombre" }} {{ h.apellido || "" }}</span>
              </div>

              <div class="mini">
                <div><b>ID:</b> {{ h.id ?? "-" }}</div>
                <div><b>Fecha:</b> {{ h.fechaNacimiento ?? "-" }}</div>
                <div v-if="h.genero !== undefined"><b>Género:</b> {{ h.genero || "-" }}</div>
                <div v-if="h.provincia !== undefined"><b>Provincia:</b> {{ h.provincia || "-" }}</div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";
import { consultarPorIdFachada } from "@/client/MatriculaClient.js";
import { obtenerTokenFachada } from "@/client/Authorization";

export default {
  data() {
    return {
      id: null,
      estudiante: null,
      mensaje: "",
      ok: true,
      hijos: [],
      hijosCargados: false,
    };
  },
  computed: {
    linkHijos() {
      if (!this.estudiante?.links) return null;
      return this.estudiante.links.find((l) => l.rel === "hijos") || null;
    },
  },
  methods: {
    limpiar() {
      this.estudiante = null;
      this.hijos = [];
      this.hijosCargados = false;
      this.mensaje = "";
      this.ok = true;
    },

    async consultar() {
      if (!this.id) {
        this.ok = false;
        this.mensaje = "Ingresa un ID válido";
        return;
      }
      try {
        const token = await obtenerTokenFachada();
        const data = await consultarPorIdFachada(this.id, token);
        this.estudiante = data;

        this.hijos = [];
        this.hijosCargados = false;

        this.ok = true;
        this.mensaje = "Consulta exitosa";
      } catch (e) {
        this.estudiante = null;
        this.hijos = [];
        this.hijosCargados = false;

        this.ok = false;
        const status = e?.response?.status;
        this.mensaje =
          status === 404
            ? "No existe ese ID (404)"
            : "Error consultando: " + (e?.response?.data?.message || e.message);
      }
    },

    async cargarHijos() {
      if (!this.linkHijos?.href) return;

      try {
        const token = await obtenerTokenFachada();
        const r = await axios.get(this.linkHijos.href, {
          headers: { Authorization: `Bearer ${token}` },
        });
        this.hijosCargados = true;

        this.ok = true;
        this.mensaje = `Hijos cargados: ${this.hijos.length}`;
      } catch (e) {
        this.hijos = [];
        this.hijosCargados = true;

        this.ok = false;
        this.mensaje =
          "Error cargando hijos: " + (e?.response?.data?.message || e.message);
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
  max-width: 900px;
  background: white;
  padding: 30px;
  border: 1px solid #ddd;
}

.header h2 {
  margin: 0 0 30px 0;
  color: #000;
  text-align: center;
  font-weight: 400;
}

.row {
  display: flex;
  gap: 10px;
  align-items: end;
  flex-wrap: wrap;
  justify-content: center;
  margin-bottom: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.field label {
  font-size: 14px;
  font-weight: 400;
  color: #000;
}

input {
  width: 250px;
  padding: 10px;
  border: 1px solid #ddd;
  outline: none;
  font-size: 14px;
}

input:focus {
  border-color: #000;
}

.actions {
  display: flex;
  gap: 10px;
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

.btn.primary {
  border: 1px solid #000;
  background: white;
  color: #000;
}

.btn.primary:hover {
  background: #000;
  color: white;
}

.btn.small {
  padding: 6px 10px;
  font-size: 12px;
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

.badge.gray {
  border: 1px solid #000;
  background: white;
  color: #000;
}

.name {
  font-weight: 400;
  color: #000;
  font-size: 18px;
}

.form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 10px;
  max-width: 700px;
  margin: 0 auto;
}

.fieldbox label {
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

.chip-btn {
  padding: 6px 12px;
  border: 1px solid #000;
  cursor: pointer;
  background: white;
  color: #000;
  font-size: 12px;
}

.chip-btn:hover {
  background: #000;
  color: white;
}

.hijos {
  margin-top: 20px;
}

.hijos-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
}

.hijos-head h3 {
  margin: 0;
  color: #000;
  font-weight: 400;
}

.hint {
  color: #666;
  margin: 10px 0 0;
  text-align: center;
}

.hijos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.hijo-card {
  border: 1px solid #ddd;
  padding: 15px;
  background: white;
}

.hijo-title {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}

.name2 {
  font-weight: 400;
  color: #000;
}

.mini {
  font-size: 13px;
  color: #000;
  display: grid;
  gap: 5px;
}
</style>
