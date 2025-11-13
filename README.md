# MÓDULO 6: Desarrollo de Interfaces Interactivas con Framework VUE
María Teresa de la Fuente C.

## Ruta de repositorio: 
mt-dafonte/m6-abp4-buscador

# Actividad M6-ABP4_Manejo de Eventos en VUE

---

## Descripción
Ejercicio práctico para implementar interacción en una interfaz web utilizando Vue 3.
La aplicación permite buscar pokemones por nombre y muestra un mensaje cuando no existen coincidencias.

## Características
- Campo de búsqueda con v-model.
- Filtrado de pokemones utilizando computed.
- Mensaje de error cuando no se encuentran resultados.
- Botón para limpiar la búsqueda.
- Lista estilizada con Bootstrap.
- Código organizado por componentes.

## Tecnologías utilizadas

- Vue 3 (Composition API)
- Vite
- Bootstrap 5
- HTML / CSS / JavaScript

## Estructura del proyecto
```
src/
├── App.vue
├── main.js
└── components/
    └── ListaPokemones.vue
```

## Aprendizajes incluidos

- Manejo de eventos en Vue.
- Reactividad con ref.
- Filtrado dinámico con computed.
- Uso de v-if y v-for.
- Estilización con Bootstrap.
- Organización del proyecto mediante componentes.


### Instalación y ejecución

1. Clonar este repositorio o copiar los archivos en el entorno local.
```
git clone https://github.com/mt-dafonte/m6-abp4-buscador.git
cd m6-abp4-buscador

```
2. **Instalar dependencias**

```
npm install
```

3. **Ejecutar el servidor de desarrollo**

```
npm run dev
```

4. **Abrir el navegador**

```
http://localhost:5173
```