<script setup>
    import { defineProps } from 'vue';

    const props = defineProps({
        calcular: Function,
        estado: Object
    });
</script>

<template>
    
        <div class="input-group mb-3">
        <input :value="props.estado.valores[0].valor" @change="props.estado.valores[0].valor = $event.target.value" type="number" class="form-control" />
        <select @change="props.estado.operador = $event.target.value" class="form-select form-select-sm">
            <option selected>Selecione um operador</option>
            <option value="+">+</option>
            <option value="-">-</option>
            <option value="*">*</option>
            <option value="/">/</option>
        </select>
        <input :value="props.estado.valores[1].valor" @change="props.estado.valores[1].valor = $event.target.value" type="number" class="form-control" />
        </div>
        <p>Resultado: {{ props.calcular() }}</p>

</template>