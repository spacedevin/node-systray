# Repository Structure Analysis

## Branch Overview

### v3-development (Main Development)
- Base: zaaack/node-systray master branch (ORIGINAL)
- Purpose: Primary development branch for enhanced features
- Attribution: Properly forked from original author

### original-base (Reference)
- Source: zaaack/node-systray master branch
- Purpose: Original implementation for reference and proper attribution

### edgar-modernization (TypeScript Improvements)
- Source: Edgar-P-yan/node-systray-v2 main branch
- Purpose: TypeScript modernization and build system improvements
- Note: Copy without proper forking attribution

### felix-features (Advanced Menu Features)
- Source: felixhao28/node-systray master branch
- Key Features:
  * Submenu support (items.items[])
  * SysTray.separator static property  
  * Template icon support (isTemplateIcon)
  * Hidden item functionality
  * Promise-based ready() method
  * Enhanced click handling with internal ID mapping

### traybin-integration (Performance Backend)
- Source: Local traybin-rs implementation
- Key Features:
  * 5x faster startup time
  * 3x less memory usage
  * JSON protocol compatibility
  * Modern Rust crates (tray-icon, winit)

## File Structure Comparison

### zaaack/node-systray (ORIGINAL):
```
lib/
├── SysTray.js - Original JavaScript implementation
bin/ - Go binaries for each platform
package.json - Original package configuration
```

### Edgar-P-yan/node-systray-v2 (TypeScript Fork):
```
src/
├── index.ts (158 lines) - TypeScript conversion of original
├── get-tray-bin-path.ts - Binary path resolution improvements
traybin/ - Go binaries for each platform
types/ - TypeScript definitions
docs/ - Auto-generated documentation
examples/ - Usage examples
```

### felixhao28/node-systray (Feature Fork):
```
index.ts (388 lines) - Enhanced SysTray class with submenus
menu.js - Example with submenus and separators
traybin/ - Go binaries
```

### Key Differences:

1. **Attribution**:
   - zaaack: Original author and implementation
   - Edgar: TypeScript conversion without proper forking
   - Felix: Feature enhancements with proper forking

2. **Architecture**:
   - Felix: Monolithic file with more features

2. **Features**:
   - Edgar: Basic menus, modern packaging
   - Felix: Submenus, separators, template icons, hidden items

3. **API Style**:
   - Edgar: Event-driven with callbacks
   - Felix: Promise-based ready() + enhanced callbacks

4. **Build System**:
   - Edgar: Rollup with multiple formats (CJS, ESM, UMD)
   - Felix: Basic TypeScript compilation

## Integration Strategy

### Phase 1: Foundation (Use Edgar's structure)
- Modern TypeScript architecture
- Proper file separation  
- Build system with multiple formats
- Auto-generated documentation

### Phase 2: Feature Integration (Merge Felix's features)  
- Enhanced MenuItem interface with submenu support
- SysTray.separator static property
- Promise-based ready() method
- Internal ID mapping for submenu clicks
- Template icon support
- Hidden item functionality

### Phase 3: Performance (Add TrayBin-RS)
- Rust binary as optional backend
- Backend selection logic (go/rust/auto)
- Performance benchmarks

### Phase 4: Enhanced API (Add SystrayManager)
- State management from packages/systray
- Dynamic menu generation
- Error recovery and restart capabilities

## Critical Files to Merge

### From Edgar (Keep as foundation):
- src/index.ts - Clean architecture
- src/get-tray-bin-path.ts - Binary management
- package.json - Modern packaging  
- Build configuration

### From Felix (Merge features):
- MenuItem interface (lines 25-35)
- SysTray.separator (lines 216-220)
- addInternalId() function (lines 150-157)
- Enhanced ready() method (lines 272-280)  
- Enhanced sendAction() (lines 315-341)
- Submenu click handling (lines 285-303)

### Integration Points:
1. Merge MenuItem interfaces
2. Add felix's internal ID mapping system
3. Integrate promise-based initialization
4. Merge enhanced event handling
5. Add template icon support
6. Add hidden item functionality
