<script setup>
import { computed, ref } from 'vue';
import has from '@/helpers/has';

const props = defineProps({
    filter: {
        type: Object,
        required: true,
    },

    filterForm: {
        type: Object,
        required: true,
    },
});

defineEmits(['removeFilter']);

let dataFilter = ref(props.filter);

const filterList = computed(() => {
    const result = [];

    props.filterForm.forEach((item) => {
        const label = item.label;
        const key = item.name;
        const type = item.type;

        if (type === 'daterange') {
            let from = dataFilter.value[item.name + '_from'];
            let to = dataFilter.value[item.name + '_to'];

            if (!from && !to) return;

            let textFrom = from ? dateHelper.formatDate(from) : '∞';
            let textTo = to ? dateHelper.formatDate(to) : '∞';

            result.push({ label, key, type, text: textFrom + ' - ' + textTo });

            return;
        }

        const value = dataFilter.value[key];

        if (!value) return;

        const options = item.options;

        let text = '';
        switch (type) {
            case 'select':
            case 'select2':
                text = options.find(x => x.value == value)?.label ?? value;
                break;
            case 'checkbox':
                text = ''; // checkbox k cần hiện true false
                break;
            case 'date':
                text = dateHelper.formatDate(value);
                break;
            default:
                text = value;
                break;
        }

        result.push({
            key,
            label,
            text,
            type,
        });
    })

    return result;
});

</script>

<template>
    <div v-if="filterList.length > 0" class="flex flex-wrap gap-2">
        <div class="rounded-md items-center bg-sky-50 ring-sky-100 text-sky-700 text-[13px] ring-1 ring-inset px-2 py-0.5" v-for="item in filterList" :key="item.key">
            <span class="font-medium">{{ item.label }}: </span>
            <span>{{ item.text }}</span>
            <button type="button" class="ml-2 font-bold" @click="$emit('removeFilter', item.key, item.type)">
                <i class="bi bi-x"></i>
            </button>
        </div>
    </div>
</template>