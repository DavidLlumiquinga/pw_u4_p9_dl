<template>
  <div class="page">
    <div class="card">
      <div class="header">
        <h2>Todos los Estudiantes</h2>
        <button class="btn primary" @click="cargar">Cargar</button>
      </div>

      <p v-if="!Array.isArray(estudiantes) || estudiantes.length === 0" class="hint">
        No hay estudiantes cargados (o la lista está vacía).
      </p>

      <div class="grid" v-else>
        <div class="est-card" v-for="est in estudiantes" :key="est.id">
          <div class="est-head">
            <span class="badge">ID {{ est.id }}</span>
            <span class="name">{{ est.nombre }} {{ est.apellido }}</span>
          </div>

          <div class="form">
            <div class="field">
              <label>Nombre</label>
              <div class="value">{{ est.nombre || "-" }}</div>
            </div>

            <div class="field">
              <label>Apellido</label>
              <div class="value">{{ est.apellido || "-" }}</div>
            </div>

            <div class="field">
              <label>Fecha Nacimiento</label>
              <div class="value">{{ est.fechaNacimiento || "-" }}</div>
            </div>

            <div class="field" v-if="est.genero !== undefined">
              <label>Género</label>
              <div class="value">{{ est.genero || "-" }}</div>
            </div>

            <div class="field" v-if="est.provincia !== undefined">
              <label>Provincia</label>
              <div class="value">{{ est.provincia || "-" }}</div>
            </div>
          </div>

          <!-- Links HATEOAS (si vienen) -->
          <div v-if="est.links && est.links.length" class="links">
            <a
              v-for="(l, idx) in est.links"
              :key="idx"
              :href="l.href"
              target="_blank"
              rel="noreferrer"
              class="link"
              >{{ l.rel }}</a
            >
          </div>
        </div>
      </div>

      <div v-if="mensaje" class="msg" :class="ok ? 'ok' : 'err'">
        {{ mensaje }}
      </div>
    </div>
  </div>
</template>

<script>
import { consultarTodosFachada } from "@/client/MatriculaClient.js";
import { obtenerTokenFachada } from "@/client/Authorization";
export default {
  data() {
    return {
      estudiantes: [],
      mensaje: "",
      ok: true,
    };
  },
  methods: {
    setMsg(ok, text) {
      this.ok = ok;
      this.mensaje = text;
      setTimeout(() => (this.mensaje = ""), 25000);
    },
    async cargar() {
      try {
        const token = await obtenerTokenFachada();
        this.estudiantes = await consultarTodosFachada(token);
        this.setMsg(true, `Cargados: ${this.estudiantes.length} estudiantes`);
      } catch (e) {
        this.setMsg(
          false,
          "Error: " + (e?.response?.data?.message || e.message)
        );
      }
    },
  },
  mounted() {
    this.cargar();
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

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

h2 {
  margin: 0;
  color: #000;
  font-weight: 400;
}

.hint {
  color: #666;
  margin: 10px 0 0;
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

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.est-card {
  border: 1px solid #ddd;
  padding: 15px;
  background: white;
}

.est-head {
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-bottom: 10px;
}

.badge {
  width: fit-content;
  padding: 5px 10px;
  border: 1px solid #000;
  background: white;
  color: #000;
  font-size: 12px;
}

.name {
  font-weight: 400;
  color: #000;
  font-size: 16px;
}

.form {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.field label {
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
  font-size: 13px;
}

.links {
  margin-top: 10px;
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.link {
  text-decoration: none;
  padding: 5px 10px;
  border: 1px solid #000;
  background: white;
  color: #000;
  font-size: 12px;
}

.link:hover {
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
</style>


