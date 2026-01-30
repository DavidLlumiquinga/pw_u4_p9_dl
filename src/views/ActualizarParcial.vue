<template>
  <div>
    <h2>Actualizar Parcialmente Estudiante</h2>
    <div class="formulario">
      <input v-model="id" type="number" placeholder="ID estudiante">
      <input v-model="nombre" type="text" placeholder="Nombre parcial">
      <input v-model="apellido" type="text" placeholder="Apellido parcial">
    </div>
    <button @click="actualizarParcialEstudiante">Actualizar Parcial</button>
    <pre>{{ resultado }}</pre>
  </div>
</template>

<script>
import { actualizaParcialFachada } from "@/client/MatriculaClient";

export default {
  data() {
    return {
      id: "",
      nombre: "",
      apellido:"",
      resultado: null
    }
  },
  methods: {
    async actualizarParcialEstudiante() {
      if (!this.id || !this.nombre) return console.warn("Debes ingresar todos los campos");
        try {
        this.resultado = await actualizaParcialFachada({
          nombre: this.nombre,
          apellido: this.apellido,
        });
        this.nombre = "";
        this.apellido = "";
      } catch (error) {
        console.error("Error al actualizar parcial estudiante", error);
        this.resultado = { error: "No se pudo actualizar parcial el estudiante" };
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
