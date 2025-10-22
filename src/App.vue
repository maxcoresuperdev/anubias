<template>
  <div id="app">
    <div class="title-bar">
      <div class="controls" v-if="!isOnline">
        <div class="circle red" @click="closeApp"><i class="fa fa-times"></i></div>
        <div class="circle yellow darken-2" @click="maxApp"><i class="fa fa-expand-alt"></i></div>
        <div class="circle green lighten-2" @click="minApp"><i class="fa fa-minus"></i></div>
      </div>
      <div class="movable">
        Anubias
        <span v-if="title.length"> - {{ title }}</span>
        <span v-if="!isSaved">*</span>
      </div>
    </div>

    <div id="dropable" ref="dropable"></div>
    <div
      id="router"
      ref="appRouter"
      @dragstart="onDragStart"
      @dragover="onDragOver"
      @dragend="onDragEnd"
      @drop="onDrop"
    >
      <router-view />
    </div>
  </div>
</template>

<script>
// CSS imports
import 'vazir-font/dist/font-face.css';
import '@fortawesome/fontawesome-free/css/all.min.css';
import 'material-icons/iconfont/material-icons.css';
import 'materialize-css/dist/css/materialize.min.css';
import 'alertifyjs/build/css/alertify.min.css';
import 'flickity/dist/flickity.min.css';
import 'vue-context/dist/css/vue-context.css';
import './assets/css/style.css';

import { fnc } from '@/assets/js/functions';

export default {
  name: 'App',
  data() {
    return {
      title: '',
      isSaved: false,
      isOnline: window.ide.isOnline,
      isInternalDrag: false,
    };
  },
  methods: {
    // ===== Drag & Drop =====
    onDragStart: () => (this.isInternalDrag = true),
    onDragEnd: () => (this.isInternalDrag = false),
    onDragOver() {
      if (!this.isInternalDrag) {
        this.$refs.dropable.style.opacity = 1;
        this.$refs.appRouter.classList.add('blur');
        clearTimeout(this.closeDragTimeout);
        this.closeDragTimeout = setTimeout(() => {
          this.$refs.dropable.style.opacity = 0;
          this.$refs.appRouter.classList.remove('blur');
        }, 1000);
      }
    },
    onDrop(event) {
      event.preventDefault();
      const file = event.dataTransfer.files[0];
      if (!file) return;

      const ext = file.name.split('.').pop();
      if (ext !== 'anb') return window.alertify.error('Invalid file type :(');

      const reader = new FileReader();
      reader.onload = (e) => this.loadProjectFile(e.target.result, file);
      reader.onerror = () => window.alertify.error('Error reading file');
      reader.readAsText(file, 'UTF-8');
    },
    loadProjectFile(content, file) {
      try {
        const json = JSON.parse(content);
        window.appData = json;
        window.project.file = file.path;
        window.project.folder = file.path.replace(file.name, '');
        window.alertify.success('Project loaded: ' + json.project.name);
        this.$router.push('/projectLoaded');
      } catch {
        window.alertify.error('Error parsing .anb file');
      }
    },

    // ===== Window Controls =====
    closeApp() {
      if (!this.title.length || !window.ide.settings.exitConfirm || this.isSaved) {
        return window.api.send('app-close', window.appData);
      }
      window.alertify.confirm(
        'The project is not saved. Are you sure?',
        'Close confirm',
        () => window.api.send('app-close', window.appData)
      );
    },
    maxApp: () => window.api.send('app-max', window.appData),
    minApp: () => window.api.send('app-min', window.appData),
  },

  mounted() {
    const self = this;

    // Prevent default dragover globally
    document.body.addEventListener('dragover', (e) => e.preventDefault());

    // Keyboard escape handler
    document.addEventListener('keyup', (e) => {
      if (e.key === 'Escape' && self.$router.history.current.name !== 'home') {
        self.$router.go(-1);
      }
    });

    // Load opened file
    window.api.receive('selected-file', (data) => {
      window.project = { ...window.project, ...data, isSave: true };
      window.appData = data.data;
      window.alertify.success('Project loaded: ' + data.basename);
      self.updateRecents(data.file);
      self.$router.push('/projectLoaded');
    });

    // Listen to app messages
    window.api.receive('message', self.handleMessage);

    // Storage updates
    window.api.receive('storage-back', (data) => {
      if (data.key === 'setting') {
        window.ide.settings = fnc.fixSetting(data);
      }
    });
  },

  beforeDestroy() {
    document.removeEventListener('keyup');
  },

  watch: {
    isSaved(newVal) {
      window.project.isSave = newVal;
    },
  },

  methods: {
    ...this.methods,
    handleMessage(data) {
      const { type, msg, save } = data;
      switch (type) {
        case 'warning':
          window.alertify.warning(msg);
          break;
        case 'error':
          window.alertify.error(msg);
          break;
        case 'success':
          window.alertify.success(msg);
          if (save) this.isSaved = true;
          break;
        default:
          window.alertify.message(msg);
      }
    },
    updateRecents(file) {
      const idx = window.ide.settings.recents.indexOf(file);
      if (idx === -1) window.ide.settings.recents.unshift(file);
      else window.ide.settings.recents = array_move(window.ide.settings.recents, idx, 0);

      if (window.ide.settings.recents.length > 5) window.ide.settings.recents.pop();

      window.api.send('storage-set', { key: 'setting', value: window.ide.settings, silent: true });
    },
  },
};
</script>

<style scoped>
#app {
  padding-top: 31px;
}
#router {
  transition: 0.3s;
}
#dropable {
  position: fixed;
  inset: 31px 0 0 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 99999;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 1s;
  pointer-events: none;
}
#dropable::after {
  content: 'You can drop project here';
  font-size: 45px;
  text-align: center;
  position: fixed;
}
.title-bar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 9999;
  background: #21252b;
  text-align: center;
}
.title-bar .controls {
  float: left;
  padding: 5px;
}
.title-bar .movable {
  display: inline-block;
  width: calc(100% - 155px);
  padding: 5px;
  position: relative;
  right: 40px;
  -webkit-user-select: none;
  -webkit-app-region: drag;
}
.title-bar .circle {
  width: 14px;
  height: 14px;
  margin: 3px 3px 3px 7px;
  display: inline-block;
  position: relative;
  background: red;
}
.title-bar .circle i {
  position: absolute;
  top: 2px;
  left: 3px;
  font-size: 9px;
  color: #333;
  opacity: 0;
  transition: opacity 0.5s;
}
.title-bar .circle:hover i {
  opacity: 1;
}
</style>
