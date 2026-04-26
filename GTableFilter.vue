<script setup>
import { ref, computed, defineAsyncComponent } from 'vue';
import GDropdown from '@/Components/Dropdown/GDropdown.vue';
import GForm from '@/Components/GForms/GForm.vue';
import GField from '@/Components/GForms/GField.vue';

const GTextInput = defineAsyncComponent(() => import('@/Components/GForms/GTextInput.vue'));
const GNumberInput = defineAsyncComponent(() => import('@/Components/GForms/GNumberInput.vue'));
const GSelect = defineAsyncComponent(() => import('@/Components/GForms/GSelect.vue'));
const GSelect2 = defineAsyncComponent(() => import('@/Components/GForms/GSelect2.vue'));
const GSwitch = defineAsyncComponent(() => import('@/Components/GForms/GSwitch.vue'));
const GCheckbox = defineAsyncComponent(() => import('@/Components/GForms/GCheckbox.vue'));
const GDatetimepicker = defineAsyncComponent(() => import('@/Components/GForms/GDatetimepicker/GDatetimepicker.vue'));

const props = defineProps({
    fields: {
        type: Object,
        default() {
            return {};
        }
    },
    schema: Array,
    columns: {
        type: Number,
        default: 1,
    }
});

const emit = defineEmits(['submitFilter', 'clearFilter']);

const filterDropdown = ref(null);

 /**
  * destructor để không tham chiếu đến props.filter
  * nếu không thì khi form filter thay đổi thì applied fiter list cũng thay đổi dù chưa nhấn submit form
  */
let dataFields = ref({...props.fields});

const triggerClass = computed(() => {
    let classes = "button dropdown-toggle icon-only table-filter__toggler";

    return classes;
});

const onSubmit = () => {
    emit('submitFilter', dataFields);
}

const onClearFilter = () => {
    emit('clearFilter');
};

const getFieldComponent = (field) => {
    return {
        'text': GTextInput,
        'number': GNumberInput,
        'date': GDatetimepicker,
        'datetime': GDatetimepicker,
        'select2': GSelect2,
        'select': GSelect,
        'switch': GSwitch,
        'checkbox': GCheckbox,
    }[field.type];
}

const normalizeFieldBinding = (field) => {

    if (field.type == 'select' || field.type == 'select2') {
        // eslint-disable-next-line
        let { type, ...bindingValue } = field;
        return bindingValue;
    }

    if (field.type === 'datetime') {
        field.enableTime = true;
        field.timepicker = true;
    }

    return field;
}

</script>
<template>
    <GDropdown
        v-if="schema && schema.length > 0"
        ref="filterDropdown"
        hide-icon
        align="bottom-start"
        class="table-actions-dropdown table-filter text-left "
        :class="[columns == 2 ? 'cols-2' : '']"
        :trigger-class="triggerClass"
        :width="columns == 2 ? 'w-120' : 'w-60'"
    >
        <template #trigger>
            <span v-tooltip :aria-label="__('table.filter')"><i class="bi bi-funnel-fill"></i></span>
        </template>
        <template #content>
            <GForm @submit="onSubmit" class="p-4 table-filter__form">
                <div class="form-fields" :class="[columns == 2 ? 'lg:grid lg:grid-cols-2 lg:gap-2' : 'space-y-3']">
                    <template v-for="field in schema" :key="field.name">
                        <GSwitch v-if="field.type === 'switch'"
                            :label="field.label"
                            v-model="dataFields[field.name]"
                            :class="[field.colspan == 2 ? 'lg:col-span-2' : '']"
                        />

                        <GCheckbox v-else-if="field.type === 'checkbox'"
                            :label="field.label"
                            v-model="dataFields[field.name]"
                            :class="[field.colspan == 2 ? 'lg:col-span-2' : '']"
                        />

                        <GField v-else-if="field.type === 'number'"
                            :label="field.label"
                            :class="[field.colspan == 2 ? 'lg:col-span-2' : '']"
                        >
                            <GNumberInput v-model="dataFields[field.name]" />
                        </GField>

                        <GField v-else-if="field.type === 'date'"
                            :label="field.label"
                            :class="[field.colspan == 2 ? 'lg:col-span-2' : '']"
                        >
                            <GDatetimepicker v-model="dataFields[field.name]" />
                        </GField>

                        <GField v-else-if="field.type === 'datetime'"
                            :label="field.label"
                            :class="[field.colspan == 2 ? 'lg:col-span-2' : '']"
                        >
                            <GDatetimepicker timepicker v-model="dataFields[field.name]" />
                        </GField>

                        <GField v-else-if="field.type === 'daterange'" :label="field.label" :class="[field.colspan == 2 ? 'lg:col-span-2' : '']">
                            <GDatetimepicker v-model="dataFields[field.name + '_from']" :placeholder="__('Từ ngày')" />
                            <GDatetimepicker v-model="dataFields[field.name + '_to']" :placeholder="__('Đến ngày')" />
                        </GField>

                        <GField :label="field.label" :class="[field.colspan == 2 ? 'lg:col-span-2' : '']" v-else>
                            <component :is="getFieldComponent(field)" class="form-sm" v-bind="normalizeFieldBinding(field)" v-model="dataFields[field.name]"></component>
                        </GField>
                    </template>
                </div>
                <div class="space-x-2">
                    <button type="submit" class="button is-primary">{{ __('table.filter_apply') }}</button>
                    <button type="button" @click="onClearFilter" class="button">{{ __('table.filter_reset') }}</button>
                </div>
            </GForm>
            <slot></slot>
        </template>
    </GDropdown>
</template>

