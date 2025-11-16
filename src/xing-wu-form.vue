<template>
  <el-form :ref="setFormRef" :model="form" v-bind="mergeProps($attrs, props)">
    <el-row>
      <template v-for="(item, index) in formItems" :key="index">
        <template v-if="item.type === 'p'">
          <div class="p-label">
            <p>{{ item.attrs.label }}</p>
          </div>
        </template>
        <template v-else-if="item.type !== 'empty'">
          <el-col :span="24 / props.column">
            <el-form-item v-bind="mergeProps(item.attrs)">
              <!-- 内容 --> <!-- 单独渲染的 -->
              <template v-if="item.type === 'solt'">
                <slot :name="item.attrs.label" />
              </template>

              <component v-else :is="item.type" :model-value="getNestedValue(form, item.attrs.prop)"
                @update:model-value="(val) => setNestedValue(form, item.attrs.prop, val)" v-bind="item.component">
                <template v-if="item.component.options">
                  <component :is="item.type == 'el-select' ? 'el-option' : (item.type.replace('-group', ''))"
                    v-for="(option, optionIndex) in item.component.options" :key="optionIndex"
                    :label="option[item.component.optionsLabelKey || 'label']"
                    :value="option[item.component.optionsValueKey || 'value'] || ''" v-bind="option">
                  </component>
                </template>

                <template v-if="item.type == 'el-upload'">
                  <img v-if="getNestedValue(form, item.attrs.prop)" :src="getNestedValue(form, item.attrs.prop)"
                    class="x-avatar" />
                  <el-icon v-else class="x-avatar-uploader-icon">
                    <component :is="item.component.icon" />
                  </el-icon>
                </template>

                <template #prepend v-if="item.component.prepend">
                  {{ item.component.prepend }}
                </template>
                <template #append v-if="item.component.append">
                  {{ item.component.append }}
                </template>
              </component>
              <p class="x-text-center x-preserve-newlines">
                {{ item.component.note }}
              </p>
            </el-form-item>
          </el-col>
        </template>
      </template>
    </el-row>
  </el-form>
</template>

<script setup name="XingWuForm">
// 三段
// el-form
// el-form-item
// item内组件
// item内组件可能存在次级组件
import { onMounted } from "vue";
import { computed, mergeProps } from "vue";

const props = defineProps({
  formItems: {
    type: Array,
    default: []
  },
  modelValue: {
    type: Object,
    default: {}
  },
  column: {
    type: Number,
    default: 1,
  },
  instance: {
    type: Object,
    default: {}
  }
})

const emit = defineEmits(['update:modelValue', 'update:instance'])

const setFormRef = (el) => {
  emit('update:instance', el);
};

const form = computed({
  get: () => {
    // console.log('props.modelValue =', props.modelValue);
    return props.modelValue;
  },
  set: (val) => {
    emit('update:modelValue', val);
  }
})

// 获取嵌套属性值
const getNestedValue = (obj, path) => {
  const keys = path.split('.')
  let current = obj
  for (const key of keys) {
    if (current && typeof current === 'object' && key in current) {
      current = current[key]
    } else {
      return undefined
    }
  }
  return current
}

// 设置嵌套属性值
const setNestedValue = (obj, path, value) => {
  const keys = path.split('.')
  let current = obj

  // 遍历到最后一个key之前
  for (let i = 0; i < keys.length - 1; i++) {
    const key = keys[i]
    if (!current[key] || typeof current[key] !== 'object') {
      current[key] = {}
    }
    current = current[key]
  }

  // 设置最后一个key的值
  const lastKey = keys[keys.length - 1]
  current[lastKey] = value

  // 触发更新
  emit('update:modelValue', { ...obj })
}

onMounted(() => {

})
</script>

<style>
/* 这个前缀理论上不会重名了 */
/* .xing-wu-form-width100 {
  width: 100%;
} */

.x-avatar {
  width: 178px;
  height: 178px;
  display: block;
}

.x-avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 178px;
  height: 178px;
  text-align: center;
}

.x-text-center {
  /* text-align: center; */
  font-size: 12px;
  color: #8c939d;
  line-height: 20px;
}

.x-preserve-newlines {
  white-space: pre-line;
}

.p-label {
  width: 100%;
  margin-bottom: 16px;
  display: block;
}

.p-label p {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  margin: 0;
  width: 100%;
}
</style>
