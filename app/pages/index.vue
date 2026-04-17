<template>
  <div class="max-w-5xl mx-auto p-4">
    <h1 class="text-3xl font-bold">前端訓練 Phase 1</h1>
    <div class="py-4">
      <h2 class="text-2xl">Btn Primary</h2>
      <div class="py-4">
        <button class="btn-primary">btn</button>
      </div>
    </div>
    <div class="py-4">
      <h2 class="text-2xl">三欄式網格</h2>
      <div class="py-4 grid grid-cols-1 gap-4 md:grid-cols-2 xl:grid-cols-3">
        <div class="grid-item">01</div>
        <div class="grid-item">02</div>
        <div class="grid-item">03</div>
        <div class="grid-item">04</div>
        <div class="grid-item">05</div>
        <div class="grid-item">06</div>
      </div>
    </div>
    <div class="py-4">
      <h2 class="text-2xl">Group</h2>
      <div class="py-4">
        <div class="py-4 grid grid-cols-1 gap-4 md:grid-cols-2 xl:grid-cols-3">
          <Card title="Card Title" content="Card Content" />
          <Card title="Card Title" content="Card Content" />
          <Card title="Card Title" content="Card Content" />
          <Card title="Card Title" content="Card Content" />
          <Card title="Card Title" content="Card Content" />
          <Card title="Card Title" content="Card Content" />
        </div>
      </div>
    </div>
  </div>
</template>