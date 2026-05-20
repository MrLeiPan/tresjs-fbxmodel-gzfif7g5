<script setup lang="ts">
import { sRGBEncoding } from 'three';
import { ref, watch, shallowRef } from 'vue';
import { Color } from 'three';

import { useRenderLoop } from '@tresjs/core';
import { OrbitControls, useTweakPane, FBXModel } from '@tresjs/cientos';

const jeepRef = shallowRef();

watch(jeepRef, ({ getModel }) => {
  const model = getModel();
  model.scale.set(0.01, 0.01, 0.01);
});
</script>

<template>
  <Suspense>
    <TresCanvas
      clear-color="#F78B3D"
      shadows
      alpha
      window-size
      power-preference="high-performance"
      :output-encoding="sRGBEncoding"
    >
      <OrbitControls />
      <TresPerspectiveCamera
        :position="[5, 5, 5]"
        :fov="75"
        :near="0.1"
        :far="1000"
      />
      <TresScene :fog="bgColor">
        <TresAmbientLight :color="0xffffff" :intensity="0.25" />
        <TresDirectionalLight
          :position="[0, 8, 4]"
          :intensity="0.7"
          cast-shadow
        />
        <FBXModel
          path="https://raw.githubusercontent.com/Tresjs/assets/main/models/fbx/low-poly-truck/Jeep_done.fbx"
          ref="jeepRef"
        />
      </TresScene>
    </TresCanvas>
  </Suspense>
</template>
