<template>
  <div class="flex justify-center p-8">
    <suspense>
      <Simpson />
    </suspense>
  </div>
</template>

<script lang="ts" setup>
import Simpson from './components/simpson.vue';

</script>

<style lang="scss" scoped></style>
