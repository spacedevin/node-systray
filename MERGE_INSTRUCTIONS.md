# Detailed Merge Instructions

## Overview
This document provides step-by-step instructions for merging the advanced features from felixhao28/node-systray into the modern TypeScript foundation from Edgar-P-yan/node-systray-v2.

## Preparation Complete ✅
- [x] Repository forked and cloned
- [x] Remote repositories added  
- [x] Branch structure created
- [x] Analysis files generated

## Phase 1: MenuItem Interface Enhancement

### Current Edgar Interface:
```typescript
export type MenuItem = {
  title: string;
  tooltip: string;  
  checked: boolean;
  enabled: boolean;
};
```

### Enhanced Felix Interface:
```typescript
export interface MenuItem {
  title: string
  tooltip: string
  checked?: boolean
  enabled?: boolean
  hidden?: boolean          // NEW: Show/hide items
  items?: MenuItem[]        // NEW: Submenu support  
  icon?: string            // NEW: Item-level icons
  isTemplateIcon?: boolean // NEW: Template icon mode
}
```

### Action Required:
1. Update `src/index.ts` MenuItem interface
2. Make properties optional with sensible defaults
3. Add submenu and template icon support

## Phase 2: Menu Interface Enhancement

### Add to Menu interface:
```typescript
export type Menu = {
  icon: string;
  title: string;
  tooltip: string;
  items: MenuItem[];
  isTemplateIcon?: boolean; // NEW: Template icon support
};
```

## Phase 3: SysTray Class Enhancement

### 3.1 Add Static Separator Property
```typescript
export class SysTray extends EventEmitter {
  // Add this static property from felix
  static separator: MenuItem = {
    title: '<SEPARATOR>',
    tooltip: '',
    enabled: true
  };
  
  // ... rest of class
}
```

### 3.2 Add Promise-based Ready System
From Felix's implementation, add:
```typescript
private _ready: Promise<void>;

constructor(conf: Conf) {
  super();
  // ... existing code
  this._ready = this.init();
}

ready(): Promise<void> {
  return this._ready;
}

private async init(): Promise<void> {
  // Merge edgar's initialization with felix's promise system
}
```

### 3.3 Add Internal ID Mapping (for submenus)
From Felix, add these functions:
```typescript
interface MenuItemEx extends MenuItem {
  __id: number;
  items?: MenuItemEx[];
}

private internalIdMap = new Map<number, MenuItem>();

function addInternalId(internalIdMap: Map<number, MenuItem>, item: MenuItemEx, counter = {id: 1}) {
  const id = counter.id++;
  internalIdMap.set(id, item);
  if (item.items != null) {
    item.items.forEach(_ => addInternalId(internalIdMap, _, counter));
  }
  item.__id = id;
}
```

### 3.4 Enhanced Click Handling
Replace edgar's simple onClick with felix's enhanced version:
```typescript
async onClick(listener: (action: ClickEvent) => void): Promise<this> {
  await this.ready();
  this._rl.on('line', (line: string) => {
    const action: ClickEvent = JSON.parse(line);
    if (action.type === 'clicked') {
      const item = this.internalIdMap.get(action.__id)!;
      action.item = Object.assign(item, action.item);
      listener(action);
    }
  });
  return this;
}
```

## Phase 4: Backend Selection (New Feature)

Add support for multiple backends:
```typescript
export interface Conf {
  menu: Menu;
  debug?: boolean;
  copyDir?: boolean | string;
  backend?: 'go' | 'rust' | 'auto'; // NEW
}

class BinaryManager {
  static async selectBinary(preference: 'go' | 'rust' | 'auto'): Promise<string> {
    // Implementation for backend selection
  }
}
```

## Phase 5: Testing Strategy

### 5.1 Basic Functionality Test
```bash
npm run build
node -e "
const { SysTray } = require('./dist');
const tray = new SysTray({
  menu: {
    icon: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8/5+hHgAHggJ/PchI7wAAAABJRU5ErkJggg==',
    title: 'Test',
    tooltip: 'Test app',
    items: [
      { title: 'Item 1', tooltip: 'First item' },
      SysTray.separator,
      { title: 'Item 2', tooltip: 'Second item' }
    ]
  }
});
console.log('✅ Basic functionality works');
"
```

### 5.2 Submenu Test
```javascript
const menu = {
  items: [
    {
      title: 'Parent Menu',
      tooltip: 'Has children',
      items: [
        { title: 'Child 1', tooltip: 'First child' },
        { title: 'Child 2', tooltip: 'Second child' }
      ]
    }
  ]
};
// Test submenu rendering and clicks
```

## Phase 6: Implementation Checklist

### Core Features:
- [ ] Enhanced MenuItem interface
- [ ] Enhanced Menu interface  
- [ ] SysTray.separator static property
- [ ] Promise-based ready() method
- [ ] Internal ID mapping system
- [ ] Enhanced click handling for submenus
- [ ] Template icon support
- [ ] Hidden item support

### Build & Package:
- [ ] TypeScript compilation works
- [ ] All output formats generate (CJS, ESM, UMD)
- [ ] Type definitions are correct
- [ ] Documentation generates properly

### Testing:
- [ ] Basic menu creation
- [ ] Menu with separators
- [ ] Menu with submenus  
- [ ] Template icons (macOS)
- [ ] Hidden item toggling
- [ ] Backend selection

## Validation Commands

```bash
# Build and type check
npm run build
npm run type-check

# Test basic import
node -e "console.log(require('./dist'))"

# Test with real menu
node examples/basic-submenu.js
```

## Common Issues and Solutions

### Issue 1: Type errors during merge
- **Solution**: Update tsconfig.json with proper type checking
- **Check**: All interfaces are properly exported

### Issue 2: Missing dependencies  
- **Solution**: Merge package.json dependencies from both sources
- **Add**: fs-extra (from felix) for enhanced file operations

### Issue 3: Binary path resolution conflicts
- **Solution**: Use edgar's clean getTrayBinPath as base, enhance with backend selection

### Issue 4: Event handling conflicts
- **Solution**: Use felix's enhanced event system but keep edgar's clean error handling

## Progress Tracking

Use this checklist to track your progress:

```bash
git add .
git commit -m "feat: enhanced MenuItem interface with submenu support"

git add .  
git commit -m "feat: add SysTray.separator static property"

git add .
git commit -m "feat: implement promise-based ready() method"

# Continue for each feature...
```

This systematic approach will ensure all features are properly integrated while maintaining the clean architecture from the edgar-base foundation.
