<script lang='ts'>
  import { ActionItem } from '@components'
  import { Dialog, Input } from '@ggchivalrous/db-ui'
  import { createEventDispatcher } from 'svelte'

  import './index.scss'

  export let visible = false
  export let name = ''
  export let title = ''
  export let place = ''
  export let saving = false

  const dispatch = createEventDispatcher<{ save: { title: string, place: string } }>()
  const form = { title: '', place: '' }

  // 每次打开时用照片当前的信息初始化表单
  $: if (visible) resetForm()

  function resetForm() {
    form.title = title || ''
    form.place = place || ''
  }

  function onSave() {
    if (saving) return
    dispatch('save', { title: form.title.trim(), place: form.place.trim() })
  }
</script>

<Dialog class='img-meta-dialog' title='编辑标题 / 地点' bind:visible appendToBody width='460px' top='15vh'>
  <div class='img-meta-name'>{name}</div>

  <ActionItem title='标题' labelWidth='50px'>
    <Input class='text-input' type='text' placeholder='留空则删除标题' bind:value={form.title} />
  </ActionItem>

  <ActionItem title='地点' labelWidth='50px'>
    <Input class='text-input' type='text' placeholder='留空则删除地点' bind:value={form.place} />
  </ActionItem>

  <p class='img-meta-tip'>
    保存后直接写入照片文件的元数据（XMP / IPTC / Windows 标题），其他软件也能读取。<br>
    首次修改前，原图会备份到同目录的 backup 文件夹（文件名_original）。
  </p>

  <footer>
    <div class='button grass' on:click={() => (visible = false)} on:keypress role='button' tabindex='-1'>取 消</div>
    <div class='button grass' class:disabled={saving} on:click={onSave} on:keypress role='button' tabindex='-1'>
      {saving ? '写入中...' : '保 存'}
    </div>
  </footer>
</Dialog>
