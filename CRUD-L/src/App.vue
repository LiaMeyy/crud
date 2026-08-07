<template>
  <div class="q-pa-md">
   <q-btn
  icon="add"
  label="Agregar curso"
  unelevated
/>
    <div v-if="loading">
      <div class="q-pa-md">
        <q-markup-table>
          <thead>
            <tr>
              <th class="text-left" style="width: 150px">
                <q-skeleton animation="blink" type="text" />
              </th>
              <th class="text-right">
                <q-skeleton animation="blink" type="text" />
              </th>
              <th class="text-right">
                <q-skeleton animation="blink" type="text" />
              </th>
              <th class="text-right">
                <q-skeleton animation="blink" type="text" />
              </th>
              <th class="text-right">
                <q-skeleton animation="blink" type="text" />
              </th>
              <th class="text-right">
                <q-skeleton animation="blink" type="text" />
              </th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="n in 5" :key="n">
              <td class="text-left">
                <q-skeleton animation="blink" type="text" width="85px" />
              </td>
              <td class="text-right">
                <q-skeleton animation="blink" type="text" width="50px" />
              </td>
              <td class="text-right">
                <q-skeleton animation="blink" type="text" width="35px" />
              </td>
              <td class="text-right">
                <q-skeleton animation="blink" type="text" width="65px" />
              </td>
              <td class="text-right">
                <q-skeleton animation="blink" type="text" width="25px" />
              </td>
              <td class="text-right">
                <q-skeleton animation="blink" type="text" width="85px" />
              </td>
            </tr>
          </tbody>
        </q-markup-table>
      </div>
    </div>
    <div v-else>
      <q-table title="CURSOS" table-header-class="mi-header" :rows="rows" :columns="columns" row-key="name"
        no-data-label="No hay cursos disponibles">
        <template v-slot:body-cell-estado="props">
          <q-td :props="props">
            <q-badge v-if="props.row.status == 0" color="green">
              Activo
            </q-badge>
            <q-badge v-else color="red">
              Inactivo
            </q-badge>
          </q-td>
        </template>
        <template v-slot:body-cell-creado="props">
          <q-td :props="props">
            <span>{{ split(props.row.createdAt) }}</span>
          </q-td>
        </template>
        <template v-slot:body-cell-opciones="props">
          <q-td :props="props">
            <q-btn flat round icon="edit" color="white" />
            <q-btn v-if="props.row.status == 0" flat round icon="close" color="red" />
            <q-btn v-else flat round icon="check" color="green" />
          </q-td>
        </template>
      </q-table>
    </div>

    <div>
      <q-dialog v-model="modal">
        <q-card style="width: 700px; max-width: 80vw">
          <q-card-section>
            Nuevo curso
          </q-card-section>

          <q-card-section class="q-pt-none">
            
          </q-card-section>

          <q-card-actions align="right" class="bg-white text-teal">
            <q-btn>Cancelar</q-btn>
            <q-btn flat label="Guardar" v-close-popup />
            
          </q-card-actions>
        </q-card>
      </q-dialog>
    </div>

  </div>
</template>

<script setup>
import axios from "axios"
import { onBeforeMount, ref } from "vue";

let rows = ref([])
let loading = ref(false)
let modal = ref(false)

onBeforeMount(async () => {
  await listarCursos()
})

async function listarCursos() {
  loading.value = true
  try {
    let res = await axios.get("http://localhost:4500/api/cursos")
    console.log(res);
    rows.value = res.data
  } catch (error) {
    console.log(error);
  } finally {
    loading.value = false
  }
}

function split(cad) {
  let r = cad.split("T")
  console.log(r);
  return r[0]
}

function abrir(){
  modal.value=true
}

const columns = ref([
  {
    name: 'nombre',
    align: 'center',
    label: 'Nombre del curso',
    field: 'nombre',
    sortable: true,
    headerClasses: ""
  },
  {
    name: 'codigo',
    align: 'center',
    label: 'Codigo del curso',
    field: 'codigo',
    sortable: true
  },
  {
    name: 'duracion',
    align: 'center',
    label: 'Duracion del curso (horas)',
    field: 'duracion',
    sortable: true
  },
  {
    name: 'creado',
    align: 'center',
    label: 'Creacion del curso',
    field: 'createdAt',
    sortable: true
  },
  {
    name: 'estado',
    align: 'center',
    label: 'Estado',
    field: 'status',
    sortable: true
  },
  {
    name: 'opciones',
    align: 'center',
    label: 'Opciones',

  },

])



</script>

<style scoped>


/* Fondo */
.q-pa-md{
    background:#f8fafc;
    min-height:100vh;
    padding:32px;
}

/* Tabla */

:deep(.q-table){
    border-radius:16px;
    overflow:hidden;
    border:1px solid #e5e7eb;
    box-shadow:0 8px 24px rgba(15,23,42,.06);
}

/* Barra superior */

:deep(.q-table__top){
    background:white;
    color:#111827;
    font-size:20px;
    font-weight:700;
    padding:20px 24px;
    border-bottom:1px solid #e5e7eb;
}

/* Header */

:deep(.mi-header){
    background:#fafafa !important;
}

:deep(.mi-header th){
    color:#6b7280 !important;
    font-weight:600;
    font-size:13px;
    text-transform:uppercase;
    letter-spacing:.05em;
    border-bottom:1px solid #e5e7eb;
}

/* Filas */

:deep(.q-table tbody tr){
    transition:.18s;
}

:deep(.q-table tbody tr:hover){
    background:#fcfcfd;
}

:deep(.q-table tbody td){
    padding:18px 16px;
    color:#374151;
    border-bottom:1px solid #f1f5f9;
}

/* Badge */

:deep(.q-badge){
    background:#ecfdf5 !important;
    color:#16a34a !important;
    border:1px solid #bbf7d0;
    font-weight:600;
    border-radius:999px;
    padding:6px 12px;
    box-shadow:none;
}

/* Botones */

:deep(.q-table .q-btn){
    border-radius:10px;
    transition:.2s;
}

:deep(.q-table .q-btn:hover){
    background:#fdf2f8;
    color:#faa9d1;
    transform:scale(1.05);
}

/* Botón principal */

.q-btn:first-child{
    background:#faa9d1;
    color:white;
    border-radius:12px;
    font-weight:600;
    text-transform:none;
    box-shadow:none;
}

.q-btn:first-child:hover{
    background:#db2777;
}

/* Modal */

:deep(.q-card){
    border-radius:18px;
    box-shadow:0 20px 40px rgba(0,0,0,.12);
}

:deep(.q-card-section:first-child){
    background:white;
    color:#111827;
    font-size:22px;
    font-weight:700;
    border-bottom:1px solid #e5e7eb;
}

:deep(.q-card-actions){
    background:#fafafa;
    border-top:1px solid #e5e7eb;
    padding:18px;
}

/* Inputs */

:deep(.q-field__control){
    border-radius:12px;
}

:deep(.q-field--focused .q-field__control){
    border:2px solid #faa9d1;
}

/* Scroll */

:deep(.q-table__middle::-webkit-scrollbar){
    height:8px;
}

:deep(.q-table__middle::-webkit-scrollbar-track){
    background:#f3f4f6;
}

:deep(.q-table__middle::-webkit-scrollbar-thumb){
    background:#d1d5db;
    border-radius:20px;
}

:deep(.q-table__middle::-webkit-scrollbar-thumb:hover){
    background:#faa9d1;
}

</style>