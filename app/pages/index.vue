<script setup lang="ts"></script>
<template>
  <UContainer class="py-8 space-y-4">
    <div>
      <UDrawer direction="right" :handle="false" :ui="{ content: 'max-w-md' }" close>
        <UButton label="Open drawer" />

        <template #title>
          <h2 class="text-xl font-medium">Some fancy Drawer</h2>
        </template>

        <template #body>
          <div class="space-y-4">
            <ul class="list-disc list-inside">
              <li>I <u>do</u> close by dragging</li>
              <li>I <u>dont</u> have a close button</li>
              <li>I am <u>not</u> scrollable on mobile</li>
            </ul>

            <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Amet, aut!</p>
            <p>Accusantium assumenda culpa eligendi est illo omnis quaerat quibusdam ut?</p>
            <p>
              Accusantium architecto blanditiis dignissimos distinctio doloremque quisquam
              repellendus sequi veniam?
            </p>
            <p>
              Distinctio dolore ea explicabo nemo numquam officia perferendis reprehenderit? Cum!
            </p>
            <p>
              Lorem ipsum dolor sit amet, consectetur adipisicing elit. Animi commodi cupiditate, ex
              nostrum pariatur repellat voluptate voluptatibus. Adipisci aperiam cumque ea, earum
              eos esse expedita illo, impedit inventore ipsa maiores officia quae, quis sequi
              veritatis vero voluptates. Ad, aperiam architecto at autem blanditiis dicta ducimus
              error esse est et ex hic ipsa iusto laudantium magni maiores minus mollitia nam natus
              nihil nisi obcaecati odit officia quae qui quidem quis rem repellendus reprehenderit
              similique sint suscipit ullam ut vel vitae voluptate voluptatibus? Amet asperiores
              blanditiis, cumque debitis dicta eos et ex excepturi illum incidunt itaque minima
              officia officiis praesentium quam qui quo reiciendis reprehenderit, ut veniam. Eius
              iusto maxime nam? Ea est mollitia pariatur perferendis, placeat quas recusandae soluta
              voluptates? A aliquam beatae cupiditate delectus dicta dignissimos ducimus eveniet
              impedit inventore iure labore minima non omnis perspiciatis praesentium quae quam,
              quisquam rerum, temporibus totam. Dicta dolore iure placeat temporibus voluptas. A
              accusamus, deleniti eum ipsa nemo suscipit tenetur totam vel voluptatem voluptatum!
              Atque eum ipsa sequi voluptatem! Ad consequuntur delectus facilis quibusdam reiciendis
              repellat reprehenderit sequi tempora tempore voluptates. Consequatur eaque facere fuga
              ipsum laboriosam qui repellendus reprehenderit sint. Deserunt labore nesciunt numquam?
              Ex exercitationem fuga natus nobis pariatur ut voluptatum!
            </p>
          </div>
        </template>

        <template #footer> Cool footer </template>
      </UDrawer>
    </div>

    <div>
      <USlideover close>
        <UButton label="Open slideover" />

        <template #title>
          <h2 class="text-xl font-medium">Some fancy Slideover</h2>
        </template>

        <template #body>
          <div class="space-y-4">
            <ul class="list-disc list-inside">
              <li>I <u>dont</u> close by dragging</li>
              <li>I <u>dont</u> close by swipe</li>
              <li>I <u>am</u> scrollable on mobile</li>
            </ul>

            <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Amet, aut!</p>
            <p>Accusantium assumenda culpa eligendi est illo omnis quaerat quibusdam ut?</p>
            <p>
              Accusantium architecto blanditiis dignissimos distinctio doloremque quisquam
              repellendus sequi veniam?
            </p>
            <p>
              Distinctio dolore ea explicabo nemo numquam officia perferendis reprehenderit? Cum!
            </p>
            <p>
              Lorem ipsum dolor sit amet, consectetur adipisicing elit. Animi commodi cupiditate, ex
              nostrum pariatur repellat voluptate voluptatibus. Adipisci aperiam cumque ea, earum
              eos esse expedita illo, impedit inventore ipsa maiores officia quae, quis sequi
              veritatis vero voluptates. Ad, aperiam architecto at autem blanditiis dicta ducimus
              error esse est et ex hic ipsa iusto laudantium magni maiores minus mollitia nam natus
              nihil nisi obcaecati odit officia quae qui quidem quis rem repellendus reprehenderit
              similique sint suscipit ullam ut vel vitae voluptate voluptatibus? Amet asperiores
              blanditiis, cumque debitis dicta eos et ex excepturi illum incidunt itaque minima
              officia officiis praesentium quam qui quo reiciendis reprehenderit, ut veniam. Eius
              iusto maxime nam? Ea est mollitia pariatur perferendis, placeat quas recusandae soluta
              voluptates? A aliquam beatae cupiditate delectus dicta dignissimos ducimus eveniet
              impedit inventore iure labore minima non omnis perspiciatis praesentium quae quam,
              quisquam rerum, temporibus totam. Dicta dolore iure placeat temporibus voluptas. A
              accusamus, deleniti eum ipsa nemo suscipit tenetur totam vel voluptatem voluptatum!
              Atque eum ipsa sequi voluptatem! Ad consequuntur delectus facilis quibusdam reiciendis
              repellat reprehenderit sequi tempora tempore voluptates. Consequatur eaque facere fuga
              ipsum laboriosam qui repellendus reprehenderit sint. Deserunt labore nesciunt numquam?
              Ex exercitationem fuga natus nobis pariatur ut voluptatum!
            </p>
          </div>
        </template>

        <template #footer> Cool footer </template>
      </USlideover>
    </div>
  </UContainer>
</template>
