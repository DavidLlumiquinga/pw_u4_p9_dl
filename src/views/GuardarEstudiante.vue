<template>
  <div>
    <h2>Guardar Estudiante</h2>
    <div class="formulario">
      <input v-model="nombre" type="text" placeholder="Nombre estudiante">
      <input v-model="apellido" type="text" placeholder="Apellido estudiante">
      <input v-model="provincia" type="text" placeholder="Provincia del estudiante">
    </div>
    <button @click="guardarEstudiante()">Guardar</button>
    <pre>{{ resultado }}</pre>
  </div>
</template>

<script>
import { guardarFachada } from "@/client/MatriculaClient";

export default {
  data() {
    return {
      nombre: "",
      apellido: "",
      provincia: "",
      resultado: null
    }
  },
  methods: {
    async guardarEstudiante() {
      if (!this.nombre || !this.apellido || !this.provincia) {
        console.warn("Debes ingresar todo");
        return;
      }
      try {
        this.resultado = await guardarFachada({
          nombre: this.nombre,
          apellido: this.apellido,
          provincia: this.provincia
        });
        this.nombre = "";
        this.apellido = "";
        this.provincia = "";
      } catch (error) {
        console.error("Error al guardar estudiante", error);
        this.resultado = { error: "No se pudo guardar el estudiante" };
      }
    },
    
  }
}
</script>

<style scoped>
input {
  margin-right: 5px;
  padding: 3px;
}

button {
  padding: 5px 10px;
}

pre {
  margin-top: 10px;
  background: #f9f9f9;
  padding: 10px;
}

.formulario {
  display: flex;
  flex-direction: column; 
  gap: 10px; 
  max-width: 300px; 
  margin-bottom: 10px;
}
</style>
