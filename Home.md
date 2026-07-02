// 辅助函数：递归读取本地目录并转化为 Bingo 要求的嵌套对象格式
function readDirectoryFiles(dirPath) {
  const result = {};
  const entries = fs.readdirSync(dirPath, { withFileTypes: true });

  for (const entry of entries) {
    const fullPath = path.join(dirPath, entry.name);
    if (entry.isDirectory()) {
      // 如果是目录，递归调用
      result[entry.name] = readDirectoryFiles(fullPath);
    } else {
      // 如果是文件，读取文本内容
      result[entry.name] = fs.readFileSync(fullPath, "utf8");
    }
  }
  return result;
}


  const sourceDir = path.join(process.cwd(), "my-files"); 

    return {
      // 2. 动态读取整个目录并作为生成目标
      files: readDirectoryFiles(sourceDir),
    };