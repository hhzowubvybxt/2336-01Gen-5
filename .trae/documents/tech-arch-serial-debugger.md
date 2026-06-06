## 1. 架构设计

```mermaid
graph TD
    subgraph "浏览器层"
        A["React UI 组件"] --> B["状态管理 (Hooks)"]
        B --> C["串口通信模块 (Web Serial API)"]
        C --> D["数据解析模块"]
        E["本地存储 (localStorage)"]
    end
    
    subgraph "硬件层"
        F["串口设备 (USB转串口/原生串口)"]
    end
    
    C <-->|Serial| F
    B <-->|读写快捷命令| E
    D -->|解析后数据| A
    A -->|用户操作| B
    C -->|原始数据| D
```

---

## 2. 技术栈说明

### 2.1 核心技术选型

- **前端框架**：React 18 + TypeScript
  - 理由：组件化开发、类型安全、生态丰富
- **构建工具**：Vite 5
  - 理由：启动速度快、HMR体验优秀、配置简单
- **UI样式**：TailwindCSS 3
  - 理由：原子化CSS、开发效率高、深色主题支持好
- **图标库**：Lucide React
  - 理由：现代化图标、与React无缝集成、轻量级
- **串口通信**：Web Serial API (浏览器原生)
  - 理由：无需安装额外运行时、原生性能、标准API
- **数据持久化**：localStorage
  - 理由：无需后端服务、快捷命令本地存储、简单可靠

### 2.2 项目结构

```
src/
├── components/
│   ├── SerialConfig.tsx        # 串口配置组件
│   ├── CommandInput.tsx        # 指令输入组件
│   ├── LogDisplay.tsx          # 日志展示组件
│   ├── QuickCommands.tsx       # 快捷命令组件
│   └── StatusBar.tsx           # 状态栏组件
├── hooks/
│   ├── useSerialPort.ts        # 串口通信Hook
│   └── useQuickCommands.ts     # 快捷命令管理Hook
├── utils/
│   ├── hexParser.ts            # 十六进制解析工具
│   └── formatters.ts           # 格式化工具函数
├── types/
│   └── index.ts                # TypeScript类型定义
├── App.tsx                     # 主应用组件
├── main.tsx                    # 入口文件
└── index.css                   # 全局样式
```

---

## 3. 路由定义

本项目为单页应用 (SPA)，无需多页面路由。

| 路径 | 页面用途 |
|-------|---------|
| / | 主界面 - 串口调试工作台 |

---

## 4. 核心数据结构与类型定义

### 4.1 类型定义

```typescript
// 串口配置参数
interface SerialConfig {
  port: SerialPort | null;
  baudRate: number;
  dataBits: 7 | 8;
  stopBits: 1 | 2;
  parity: 'none' | 'even' | 'odd';
  flowControl: 'none' | 'hardware';
}

// 连接状态
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'error';

// 日志记录
interface LogEntry {
  id: string;
  timestamp: Date;
  direction: 'send' | 'receive';
  rawHex: string;
  parsedAscii: string;
  status: 'success' | 'error';
}

// 快捷命令
interface QuickCommand {
  id: string;
  name: string;
  hexData: string;
  createdAt: number;
}

// 串口连接状态信息
interface ConnectionInfo {
  status: ConnectionStatus;
  errorMessage?: string;
  disconnectReason?: string;
}
```

---

## 5. 核心模块设计

### 5.1 串口通信模块 (useSerialPort)

**职责**：封装Web Serial API，提供连接、断开、发送、监听功能

```typescript
interface UseSerialPortReturn {
  connect: (config: Omit<SerialConfig, 'port'>) => Promise<void>;
  disconnect: () => Promise<void>;
  sendHex: (hexString: string) => Promise<void>;
  logs: LogEntry[];
  connectionInfo: ConnectionInfo;
  availablePorts: SerialPortInfo[];
  requestPort: () => Promise<SerialPort | null>;
}
```

**关键实现**：
- 使用 `navigator.serial.requestPort()` 请求端口
- 使用 `port.readable.getReader()` 监听数据接收
- 使用 `port.writable.getWriter()` 发送数据
- 监听 `disconnect` 事件处理意外断开
- 自动停止循环发送和标记断开原因

### 5.2 数据解析模块

**职责**：十六进制数据与ASCII互转、格式化展示

```typescript
// 十六进制字符串转字节数组
function hexToBytes(hex: string): Uint8Array;

// 字节数组转十六进制字符串（带空格分隔）
function bytesToHex(bytes: Uint8Array, separator?: string): string;

// 字节数组转ASCII字符串（不可打印字符用.替代）
function bytesToAscii(bytes: Uint8Array): string;

// 格式化十六进制输入（自动添加空格分隔）
function formatHexInput(input: string): string;

// 验证十六进制字符串格式
function isValidHex(str: string): boolean;
```

### 5.3 快捷命令管理模块 (useQuickCommands)

**职责**：快捷命令的增删改查、本地存储

```typescript
interface UseQuickCommandsReturn {
  commands: QuickCommand[];
  addCommand: (name: string, hexData: string) => void;
  removeCommand: (id: string) => void;
  executeCommand: (id: string) => void;
}
```

---

## 6. 关键功能实现方案

### 6.1 连接断开检测

1. 监听 `navigator.serial.addEventListener('disconnect')` 事件
2. 在读取循环中捕获 `NetworkError` 异常
3. 断开时：
   - 将 `connectionInfo.status` 设置为 `'disconnected'`
   - 设置 `disconnectReason` 字段说明原因
   - 清除所有定时器（循环发送）
   - 在日志中添加系统断开记录

### 6.2 循环发送功能

1. 使用 `setInterval` 实现定时发送
2. 断开连接时自动 `clearInterval`
3. 用户可配置发送间隔（毫秒）
4. 发送失败时自动停止并记录错误

### 6.3 日志滚动与性能优化

1. 使用虚拟滚动（可选）或限制最大日志条数（默认1000条）
2. 新日志自动滚动到底部，支持暂停滚动
3. 日志项使用 `React.memo` 优化重渲染

### 6.4 十六进制输入格式化

1. 自动去除非十六进制字符
2. 每两个字符自动添加空格分隔
3. 实时验证输入格式
4. 支持粘贴格式自动修正

---

## 7. 浏览器兼容性

- **推荐浏览器**：Chrome 89+ / Edge 89+ / Opera 75+
- **不支持**：Firefox、Safari（Web Serial API未实现）
- **降级方案**：检测浏览器支持情况，不支持时显示友好提示
