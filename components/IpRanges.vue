<template>
  <CommonInfoBlock
    title="Russian IP Ranges"
    icon-name="ic:outline-dns"
    description="Generates geoip:ru CIDR list once a week."
  >
    <div class="flex flex-col items-center gap-3 p-4 text-center">
      <a
        href="/geoip-ru.json"
        download="geoip-ru.json"
        class="hover:bg-obsidian-900 rounded-full bg-fuchsia-700 px-4 py-1 font-medium transition-colors"
      >
        Download CIDR list (JSON)
      </a>
    </div>
  </CommonInfoBlock>
</template>
