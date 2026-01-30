<template>
  <div>
    <h2>Borrar Estudiante</h2>
    <div class="formulario">
    <input v-model="nombre" type="text" placeholder="Nombre Estudiante">
    <input v-model="apellido" type="text" placeholder="Apellido Estudiante">
    </div>
    <button @click="borrarEstudiante">Borrar</button>
    <pre>{{ resultado }}</pre>
  </div>
</template>

<script>
import { borrarFachada } from "@/client/MatriculaClient";

export default {
  data() {
    return {
      nombre: "",
      apellido: "",
      resultado: null
    }
  },
  methods: {
    async borrarEstudiante() {
      if (!this.nombre || !this.apellido) return console.warn("Debes ingresar nombre y apellido");
      try {
        await borrarFachada(this.nombre || this.apellido);
        this.resultado = `Estudiante ${this.nombre, this.apellido} eliminado`;
        console.log(this.resultado);
      } catch (error) {
        console.error("Error", error);
      }
    }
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
