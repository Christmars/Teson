# 前端测试详细指南

## 1. 前端测试概述

前端测试旨在验证Web/移动端应用的UI展示、交互逻辑、兼容性、性能与可访问性，确保用户在各种设备和浏览器上获得一致且流畅的体验。

## 2. 前端测试类型

### 2.1 单元测试（Unit Testing）

**目标**：测试独立的函数、组件或模块。

**测试对象**：
- JavaScript/TypeScript函数
- React/Vue/Angular组件
- 工具函数与helper
- 状态管理（Redux/Vuex）

**工具**：
- **Jest**：JavaScript测试框架（推荐）
- **Vitest**：基于Vite的测试框架（快速）
- **Mocha**：灵活的JavaScript测试框架
- **Karma**：浏览器端测试执行器

**示例（Jest + React）**：
```javascript
// Button.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Button from './Button';

describe('Button Component', () => {
  test('renders with correct text', () => {
    render(<Button>Click me</Button>);
    const button = screen.getByText('Click me');
    expect(button).toBeInTheDocument();
  });

  test('calls onClick handler when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    const button = screen.getByText('Click me');
    fireEvent.click(button);
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### 2.2 组件测试（Component Testing）

**目标**：测试组件渲染、交互与状态变化。

**工具**：
- **React Testing Library**：React组件测试（推荐）
- **Vue Test Utils**：Vue组件测试
- **Angular Testing Library**：Angular组件测试
- **Enzyme**：React组件测试（较老，不推荐新项目）

**示例（React Testing Library）**：
```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import LoginForm from './LoginForm';

test('submits form with username and password', async () => {
  const mockSubmit = jest.fn();
  render(<LoginForm onSubmit={mockSubmit} />);
  
  const usernameInput = screen.getByLabelText(/username/i);
  const passwordInput = screen.getByLabelText(/password/i);
  const submitButton = screen.getByRole('button', { name: /login/i });
  
  await fireEvent.change(usernameInput, { target: { value: 'testuser' } });
  await fireEvent.change(passwordInput, { target: { value: 'password123' } });
  await fireEvent.click(submitButton);
  
  expect(mockSubmit).toHaveBeenCalledWith({
    username: 'testuser',
    password: 'password123'
  });
});
```

### 2.3 集成测试（Integration Testing）

**目标**：测试多个组件/模块协同工作。

**测试对象**：
- 组件间通信
- 路由跳转
- API调用与数据流转
- 状态管理集成

**示例（测试API调用）**：
```javascript
import { render, screen, waitFor } from '@testing-library/react';
import { rest } from 'msw';
import { setupServer } from 'msw/node';
import UserProfile from './UserProfile';

const server = setupServer(
  rest.get('/api/user', (req, res, ctx) => {
    return res(ctx.json({ id: 1, name: 'John Doe' }));
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('displays user data from API', async () => {
  render(<UserProfile />);
  
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  
  await waitFor(() => {
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });
});
```

### 2.4 端到端测试（E2E Testing）

**目标**：模拟真实用户操作，测试完整业务流程。

**工具**：
- **Playwright**：现代化E2E测试工具（推荐）
- **Cypress**：开发者友好的E2E测试
- **Selenium WebDriver**：跨浏览器E2E测试
- **Puppeteer**：Chrome无头浏览器自动化

**示例（Playwright）**：
```javascript
// e2e/login.spec.js
const { test, expect } = require('@playwright/test');

test('user can login', async ({ page }) => {
  await page.goto('https://example.com/login');
  
  await page.fill('#username', 'testuser');
  await page.fill('#password', 'password123');
  await page.click('button[type="submit"]');
  
  await expect(page).toHaveURL('https://example.com/dashboard');
  await expect(page.locator('h1')).toHaveText('Welcome, testuser!');
});
```

**示例（Cypress）**：
```javascript
// cypress/e2e/login.cy.js
describe('Login Flow', () => {
  it('should login successfully with valid credentials', () => {
    cy.visit('/login');
    
    cy.get('[data-testid="username"]').type('testuser');
    cy.get('[data-testid="password"]').type('password123');
    cy.get('[data-testid="login-button"]').click();
    
    cy.url().should('include', '/dashboard');
    cy.get('h1').should('contain', 'Welcome, testuser!');
  });
});
```

### 2.5 视觉回归测试（Visual Regression Testing）

**目标**：检测UI意外变更。

**工具**：
- **Percy**：视觉回归测试平台
- **BackstopJS**：视觉回归测试工具
- **Chromatic**：Storybook视觉测试
- **Screener**：自动化视觉测试

**示例（BackstopJS配置）**：
```javascript
// backstop.json
{
  "id": "frontend_visual_test",
  "viewports": [
    { "label": "desktop", "width": 1920, "height": 1080 },
    { "label": "mobile", "width": 375, "height": 667 }
  ],
  "scenarios": [
    {
      "label": "Homepage",
      "url": "https://example.com",
      "selectors": ["document"]
    }
  ]
}
```

### 2.6 可访问性测试（Accessibility Testing）

**目标**：确保应用符合WCAG标准，可被残障人士使用。

**工具**：
- **axe-core**：可访问性测试引擎
- **Pa11y**：自动化可访问
- **Lighthouse**：Google可访问性审计工具
- **jest-axe**：Jest可访问性测试插件

**示例（jest-axe）**：
```javascript
import { render } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';
import LoginForm from './LoginForm';

expect.extend(toHaveNoViolations);

test('LoginForm should have no accessibility violations', async () => {
  const { container } = render(<LoginForm />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### 2.7 性能测试（Performance Testing）

**目标**：评估前端应用加载速度与运行性能。

**指标**：
- **FCP**（First Contentful Paint）：首次内容绘制
- **LCP**（Largest Contentful Paint）：最大内容绘制
- **CLS**（Cumulative Layout Shift）：累积布局偏移
- **FID**（First Input Delay）：首次输入延迟
- **TTI**（Time to Interactive）：可交互时间

**工具**：
- **Lighthouse**：性能审计工具
- **WebPageTest**：深度性能分析
- **Chrome DevTools**：性能分析
- **Sitespeed.io**：持续性能监控

## 3. 前端测试最佳实践

### 3.1 测试金字塔在前端的应用
```
        /\
       /E2E\       (少量：关键业务流程)
      /______\
     /        \     
    / Integration\   (适量：API集成/路由)
   /____________\
  /              \  
 /  Unit Tests     \ (大量：组件/函数单元测试)
/__________________\
```

### 3.2 编写可测试代码
- **组件解耦**：避免紧耦合，使用props/events通信
- **单一职责**：每个组件/函数只做一件事
- **依赖注入**：便于mock依赖
- **避免随机性**：不使用随机值，使用固定seed

### 3.3 测试覆盖策略
- **优先测试核心业务逻辑**
- **边界条件与异常场景必须覆盖**
- **不追求100%覆盖，关注关键路径**
- **使用覆盖率工具识别未覆盖代码**

### 3.4 测试数据管理
- **使用Mock Service Worker (MSW) 模拟API**
- **使用测试固件（Fixtures）管理测试数据**
- **避免测试间数据依赖**
- **每个测试独立setup与teardown**

## 4. 前端测试工具对比

| 工具 | 类型 | 优势 | 劣势 | 适用场景 |
|------|------|------|----------|----------|
| Jest | 单元测试 | 零配置、快照测试、Mock功能强大 | 浏览器API需polyfill | React/Vue单元测试 |
| Playwright | E2E测试 | 跨浏览器、快速、可靠 | 学习曲线 | 跨浏览器E2E测试 |
| Cypress | E2E测试 | 实时重载、调试友好 | 仅支持Chrome系 | 快速E2E测试开发 |
| React Testing Library | 组件测试 | 鼓励良好测试实践 | 仅限React | React组件测试 |
| axe-core | 可访问性 | 全面WCAG规则 | 需集成到测试流程 | 可访问性合规测试 |

## 5. 前端测试CI/CD集成

### 5.1 GitHub Actions示例
```yaml
# .github/workflows/frontend-test.yml
name: Frontend Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v3
        with:
          name: test-coverage
          path: coverage/
```

### 5.2 测试报告与监控
- **使用Allure生成测试报告**
- **集成Codecov跟踪代码覆盖率**
- **使用Sentry监控生产环境错误**
- **使用LogRocket录制用户会话排查问题**

## 6. 常见前端测试问题与解决方案

### 6.1 异步代码测试
```javascript
// 使用async/await
test('fetches user data', async () => {
  const user = await fetchUser(1);
  expect(user.name).toBe('John Doe');
});

// 使用waitFor
test('displays loading state', async () => {
  render(<UserProfile userId={1} />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  await waitFor(() => {
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });
});
```

### 6.2 Mock与Stub
```javascript
// Mock模块
jest.mock('./api');
import { fetchUser } from './api';
fetchUser.mockResolvedValue({ name: 'John Doe' });

// Stub时间
jest.useFakeTimers();
jest.advanceTimersByTime(1000);
```

### 6.3 测试弹窗与路由
```javascript
// 测试路由
import { MemoryRouter } from 'react-router-dom';
render(
  <MemoryRouter initialEntries={['/login']}>
    <App />
  </MemoryRouter>
);

// 测试弹窗
test('opens modal on button click', () => {
  render(<App />);
  fireEvent.click(screen.getByText('Open Modal'));
  expect(screen.getByRole('dialog')).toBeInTheDocument();
});
```

## 7. 移动端前端测试

### 7.1 响应式测试
- **使用Viewport元数据设置设备尺寸**
- **使用Chrome DevTools设备模拟**
- **真实设备云端测试（BrowserStack/Sauce Labs）**

### 7.2 移动端特定测试
- **触摸事件测试**
- **手势测试（滑动/缩放）**
- **横竖屏切换测试**
- **网络条件模拟（弱网/离线）**

## 8. 参考资源

- [Jest官方文档](https://jestjs.io/)
- [Playwright官方文档](https://playwright.dev/)
- [Cypress官方文档](https://www.cypress.io/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)
- [WCAG可访问性指南](https://www.w3.org/WAI/WCAG21/quickref/)
- [Web.dev性能优化](https://web.dev/performance/)
