  next-sdk/packages/webmcp-cli/src/bash-executor.* 的 shell 探测逻辑需要把 System32\bash.exe 和 WindowsApps\bash.exe 这两条 WSL 桥接器显式排除，不能仅靠 where bash 命中就信任。


   mode: 'light',
     styles: {
        position: 'fixed',
        inset: '0',
    },
    colors:['rgb(65, 205, 252)', 'rgb(137, 237, 24)', 'rgb(254, 76, 70)', 'rgb(240, 36, 233)'] ,
    borderWidth: 8 ,// 边框厚度（默认：8）
    glowWidth: 60 // 发光效果宽度（默认：200）