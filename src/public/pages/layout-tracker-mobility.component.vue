<script>
import SidebarTrackerMobility from '../components/sidebar-tracker-mobility.component.vue'
import ToolbarTrackerMobility from '../components/toolbar-tracker-mobility.component.vue'

export default {
  name: 'layout-tracker-mobility',

  components: {
    SidebarTrackerMobility,
    ToolbarTrackerMobility
  },

  data() {
    return {
      isSidebarOpen: false
    }
  },

  methods: {
    toggleSidebar() {
      this.isSidebarOpen = !this.isSidebarOpen;
      console.log('[LAYOUT] Sidebar toggled:', this.isSidebarOpen);
    },

    closeSidebar() {
      this.isSidebarOpen = false;
      console.log('[LAYOUT] Sidebar closed');
    }
  },

  created() {
    console.log('Layout creado de manera exitosa');
  }
}
</script>

<template>
  <div class="layout-container">
    <!-- Sidebar desplegable -->
    <SidebarTrackerMobility 
      :isOpen="isSidebarOpen"
      @close="closeSidebar"
      @navigate="closeSidebar"
    />

    <!-- Contenedor principal que incluye toolbar y contenido -->
    <div class="main-content">
      <!-- Toolbar fijo en la parte superior -->
      <ToolbarTrackerMobility @toggle-sidebar="toggleSidebar" />

      <!-- Área de contenido principal donde se renderizarán las rutas -->
      <main class="content-area">
        <router-view />
      </main>
    </div>
  </div>
</template>

<style scoped>
.layout-container {
  display: flex;
  height: 100vh;
  width: 100%;
  overflow: hidden;
}

.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 100%;
}

.content-area {
  flex: 1;
  overflow: hidden;
  background-color: var(--color-background);
  display: flex;
  flex-direction: column;
  transition: background-color 0.2s ease;
}
</style>