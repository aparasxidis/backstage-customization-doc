# Backstage Customization Demo with Claude AI

This document tracks rapid customizations made to a Backstage application using Claude AI to showcase the power of AI-assisted development.

## Project Overview

**Goal**: Demonstrate how AI can rapidly customize both frontend and backend aspects of Backstage to add valuable functionality.

**Backstage Instance**: Running on Docker Compose with PostgreSQL backend at `http://localhost:7007`

---

## ✅ SUCCESSFUL CUSTOMIZATIONS COMPLETED

### 1. 🎨 Custom Theme & Branding - COMPLETED ✅
**Status**: 🎯 COMPLETED  
**Time**: 60 minutes total
**URL**: http://localhost:7007

#### 📝 Final Working Implementation Steps

**CRITICAL DISCOVERY**: Backstage requires official theming approach + incremental changes to avoid breaking UI elements.

#### **What Works - Official Backstage Theming:**

1. **✅ Fixed Docker Configuration First** (`docker-compose.prod.yaml`)
   ```yaml
   # REQUIRED: Build from source instead of pre-built image
   build:
     context: .
     dockerfile: packages/backend/Dockerfile
   ```

2. **✅ Created Official Theme Configuration** (`packages/app/src/themes.ts`)
   ```typescript
   export const customLightTheme = createUnifiedTheme({
     ...createBaseThemeOptions({
       palette: {
         ...palettes.light,
         primary: {
           main: '#6B46C1', // Purple for primary actions
         },
         secondary: {
           main: '#EA580C', // Orange for secondary actions
         },
       },
     }),
     fontFamily: 'Inter, "Helvetica Neue", Arial, sans-serif',
     defaultPageTheme: 'home',
   });
   ```

3. **✅ Updated App.tsx with Theme Providers** 
   ```typescript
   themes: [
     {
       id: 'light',
       title: 'Custom Light Theme',
       variant: 'light',
       Provider: ({ children }) => (
         <UnifiedThemeProvider theme={customLightTheme}>
           {children}
         </UnifiedThemeProvider>
       ),
     },
     // ... dark theme
   ]
   ```

4. **✅ Applied Incremental CSS Customization** (`packages/app/public/custom-styles.css`)
   ```css
   /* Purple primary buttons */
   .MuiButton-containedPrimary {
     background-color: #6B46C1 !important;
   }

   /* Purple links */
   a {
     color: #6B46C1;
   }

   a:hover {
     color: #553C9A;
     text-decoration: underline;
   }
   ```

5. **✅ Custom AI-Themed Logo** (`packages/app/src/components/Root/LogoFull.tsx`)
   - Gradient text logo: "Demo AI Backstage"
   - Geometric AI-inspired design
   - Both full and icon versions created

#### **Critical Lessons Learned:**

1. **NEVER break the sidebar/header** - User feedback: "i still dont see the left sided bar and top left logo"
2. **Button text must remain visible** - User feedback: "I cannot see the white letters of CREATE button"
3. **Apply changes incrementally** - Test each change individually
4. **Use official Backstage theming** - CSS-only approaches are fragile
5. **Always rebuild Docker** - `yarn build:all && yarn build:backend && docker-compose up --build -d`

#### **Files Modified:**
- `docker-compose.prod.yaml` (CRITICAL FIX)
- `packages/app/src/themes.ts` (NEW)
- `packages/app/src/App.tsx` (Theme integration)
- `packages/app/public/custom-styles.css` (NEW - Incremental colors)
- `packages/app/src/components/Root/LogoFull.tsx` (NEW - Custom logo)
- `packages/app/src/components/Root/LogoIcon.tsx` (NEW - Custom icon)

#### **Current Visual State:**
- ✅ Purple primary buttons (#6B46C1) - visible and working
- ✅ Purple links with hover effects - working
- ✅ Custom AI-themed logo with gradients - working  
- ✅ Orange secondary color defined (not visible on current page)
- ✅ All UI elements (sidebar, header, navigation) intact

---

### 2. 📊 Custom Dashboard Widget - COMPLETED ✅
**Status**: 🎯 COMPLETED
**Time**: 25 minutes
**URL**: http://localhost:7007

#### 📝 Implementation Steps
1. ✅ **Created dashboard widget component** (`packages/app/src/components/DashboardWidget/DashboardWidget.tsx`)
   - Material-UI cards with metrics
   - Progress bars for visual indicators  
   - Grid layout for responsiveness
   - Mock data for system metrics

2. ✅ **Built custom homepage** (`packages/app/src/components/home/HomePage.tsx`)
   - Combined dashboard widget with catalog
   - Professional header with subtitle
   - Grid layout for organized display

3. ✅ **Updated App.tsx routing**
   - Changed root route from catalog redirect to custom HomePage
   - Maintained all existing routes
   - Integrated new components

#### **Dashboard Features Implemented:**
- **Total Services**: Shows count of registered services (Mock: 42)
- **Service Health**: Health percentage with progress bar (Mock: 90%)
- **Active Deployments**: Current deployment count (Mock: 12)  
- **Code Quality**: SonarQube-style score with progress (Mock: 87/100)
- **Test Coverage**: Percentage with visual indicator (Mock: 73%)
- **Security Issues**: Open vulnerability count (Mock: 5)

#### **Files Created:**
- `packages/app/src/components/DashboardWidget/DashboardWidget.tsx` (NEW)
- `packages/app/src/components/DashboardWidget/index.ts` (NEW)
- `packages/app/src/components/home/HomePage.tsx` (NEW)
- `packages/app/src/components/home/index.ts` (NEW)

---

### 3. 🎯 Sidebar Customization + AWS Resources Page - COMPLETED ✅
**Status**: 🎯 COMPLETED
**Time**: 35 minutes total
**URL**: http://localhost:7007

### 4. 📚 Catalog Customization Research & Documentation - COMPLETED ✅
**Status**: 🎯 COMPLETED  
**Time**: 20 minutes total
**URL**: [CATALOG-CUSTOMIZATION-GUIDE.md](./CATALOG-CUSTOMIZATION-GUIDE.md)

#### 📝 Catalog Customization Research Overview

After encountering issues with catalog customization implementation, comprehensive research was conducted on the official Backstage catalog customization approaches. All findings and best practices have been documented for future reference.

#### **Key Findings from Official Documentation**:

##### **1. Official Customization Approaches** 📋
- **Pagination**: Enable paginated table view for large entity sets ✅
- **Initial Filters**: Set default filter selections (owned/starred/all) ✅
- **Column Customization**: Add custom columns using `CatalogTableColumnsFunc` ✅
- **Action Customization**: Add custom action buttons to catalog entries
- **Filter Customization**: Create custom filters with predicate queries
- **Advanced Customization**: Build fully custom catalog pages

### 5. 📊 Catalog Custom Columns Implementation - COMPLETED ✅
**Status**: 🎯 COMPLETED  
**Time**: 45 minutes total  
**URL**: http://localhost:7007/catalog

#### 📝 Custom Table Columns Overview

Successfully implemented custom table columns in the Backstage catalog using the official `CatalogTableColumnsFunc` API. Added visual tags and lifecycle status columns with Material-UI chip components.

#### **Implementation Approach - INCREMENTAL & SAFE** ✅

Following the lesson learned from the previous white screen error, this implementation used a careful incremental approach:

1. **Research Phase**: Study official documentation and `CatalogTableColumnsFunc` API
2. **Entity Preparation**: Add tags metadata to example entities
3. **Component Creation**: Build custom column components with proper typing
4. **Integration**: Update App.tsx with official API usage
5. **Testing**: Verify no white screen errors and functionality works

#### **Custom Columns Implemented**:

##### **1. Tags Column** 🏷️
- **Display**: Visual chips showing entity tags
- **Smart Truncation**: Shows first 3 tags + counter for additional tags
- **Styling**: Primary theme color chips with consistent sizing
- **Fallback**: Shows "-" when no tags are present

##### **2. Lifecycle Column** 🔄
- **Visual Status**: Color-coded chips for lifecycle stages
- **Color Scheme**:
  - `experimental` → Orange (#FF9800)
  - `production` → Green (#4CAF50)
  - `deprecated` → Red (#F44336)
  - `unknown` → Default gray

#### **Technical Implementation Details**:

##### **File**: `packages/app/src/components/catalog/CustomColumns.tsx` ✅
```typescript
import React from 'react';
import { CatalogTableColumnsFunc } from '@backstage/plugin-catalog';
import { CatalogTable } from '@backstage/plugin-catalog-react';
import { Entity } from '@backstage/catalog-model';
import { Chip, Box, makeStyles } from '@material-ui/core';
import { TableColumn } from '@backstage/core-components';

const useStyles = makeStyles(theme => ({
  tagChip: {
    margin: theme.spacing(0.25),
    height: '18px',
    fontSize: '10px',
    backgroundColor: theme.palette.primary.light,
    color: theme.palette.primary.contrastText,
  },
  lifecycleChip: {
    height: '20px',
    fontSize: '11px',
    fontWeight: 'bold',
  },
  // Color schemes for lifecycle stages...
}));

export const createCustomColumns: CatalogTableColumnsFunc = entityListContext => {
  const defaultColumns = CatalogTable.defaultColumnsFunc(entityListContext);
  
  const tagsColumn: TableColumn<any> = {
    title: 'Tags',
    field: 'metadata.tags',
    width: '200px',
    render: (rowData: any) => <TagsCell entity={rowData} />,
  };

  const lifecycleColumn: TableColumn<any> = {
    title: 'Lifecycle',
    field: 'spec.lifecycle',
    width: '100px',
    render: (rowData: any) => <LifecycleCell entity={rowData} />,
  };

  // Insert custom columns after name but before system/owner
  return [
    defaultColumns[0], // Name column
    tagsColumn,
    lifecycleColumn,
    ...defaultColumns.slice(1), // Remaining default columns
  ];
};
```

##### **File**: `packages/app/src/App.tsx` (Updated) ✅
```typescript
import { createCustomColumns } from './components/catalog/CustomColumns';

// In routes section:
<Route path="/catalog" element={
  <CatalogIndexPage 
    pagination 
    initiallySelectedFilter="owned" 
    kinds={['Component', 'API', 'System', 'Domain', 'Resource', 'Location']} 
    columns={createCustomColumns} 
  />
} />
```

##### **Entity Examples with Tags** ✅
Updated `examples/entities.yaml` with meaningful tag metadata:

```yaml
# Frontend component
metadata:
  name: example-website
  tags: ['frontend', 'react', 'typescript']
  
# Backend service  
metadata:
  name: payment-service
  tags: ['backend', 'payments', 'nodejs', 'critical']
  
# API service
metadata:
  name: example-grpc-api
  tags: ['api', 'grpc', 'protocol-buffers']
```

#### **Key Architectural Decisions** 🏗️

##### **1. Use Official `CatalogTableColumnsFunc` API**
- **Why**: Ensures type safety and compatibility with Backstage updates
- **Benefit**: Avoids white screen errors experienced with direct table overrides
- **Pattern**: Extend default columns rather than replace them

##### **2. Smart Column Ordering**
- **Strategy**: Insert custom columns after Name but before System/Owner
- **Reasoning**: Name is the primary identifier, followed by metadata (tags/lifecycle), then relationship data
- **Implementation**: `[nameColumn, tagsColumn, lifecycleColumn, ...remainingColumns]`

##### **3. Visual Design Consistency**
- **Color Scheme**: Follow Material-UI theme colors
- **Sizing**: Consistent chip heights and font sizes
- **Spacing**: Proper margin and padding using theme spacing
- **Responsive**: Columns have fixed widths to prevent layout shifts

#### **Lessons Learned from Implementation** 📚

##### **✅ What Worked**:
1. **Incremental Development**: Adding one column at a time and testing
2. **Official API Usage**: Using `CatalogTableColumnsFunc` prevents breaking changes
3. **Type Safety**: Proper TypeScript interfaces prevent runtime errors
4. **Material-UI Components**: Chip components provide professional appearance
5. **Entity Metadata**: Tags in `metadata.tags` follow Backstage conventions

##### **⚠️ Critical Patterns to Follow**:
1. **Always use `CatalogTable.defaultColumnsFunc()`** as the base
2. **Import proper types**: `CatalogTableColumnsFunc`, `TableColumn`, `Entity`
3. **Handle missing data**: Provide fallbacks for undefined fields
4. **Test incrementally**: Build and deploy after each change
5. **Follow Material-UI patterns**: Use `makeStyles` and theme variables

#### **Current Catalog Features** 📊

The catalog now includes these working customizations:
- ✅ **Pagination**: For handling large entity lists
- ✅ **Initial Filter**: Defaults to "owned" entities
- ✅ **Entity Kinds**: Shows Components, APIs, Systems, etc.
- ✅ **Custom Tags Column**: Visual chips showing technology tags
- ✅ **Custom Lifecycle Column**: Color-coded status indicators

#### **Files Created/Modified**:
- ✅ **NEW**: `packages/app/src/components/catalog/CustomColumns.tsx`
- ✅ **UPDATED**: `packages/app/src/App.tsx` (Added custom columns)
- ✅ **UPDATED**: `examples/entities.yaml` (Added tags to entities)

#### **Next Implementation Options**:
Based on successful patterns, the next catalog customizations could include:
1. **Custom Entity Actions**: Add action buttons (Deploy, Monitor, etc.)
2. **Custom Entity Filters**: Filter by technology stack or security tier
3. **Entity Health Status**: Add health check indicators

### 6. 🔧 Sidebar Filtering Fix - COMPLETED ✅
**Status**: 🎯 COMPLETED  
**Time**: 15 minutes total  
**URL**: http://localhost:7007/catalog (via sidebar navigation)

#### 📝 Sidebar Filtering Issue Resolution

Successfully resolved sidebar filtering issues where "Services", "Websites", and "Libraries" filters were not returning results. The problem was missing entity types in the catalog data.

#### **Problem Identified** 🚨

Users reported that sidebar navigation filters were not working:
- ✅ **Domains** and **Systems** filters worked (these are entity **kinds**)
- ❌ **Services**, **Websites**, **Libraries** filters didn't work (these are entity **types**)

#### **Root Cause Analysis** 🔍

The issue was **missing entity data**, not broken filtering logic:

1. **Sidebar Links Were Correct** ✅
   ```typescript
   // Root.tsx - Correctly configured filters
   <SidebarSubmenuItem
     title="Services"
     to="catalog?filters[kind]=component&filters[spec.type]=service"
   />
   <SidebarSubmenuItem
     title="Libraries"  
     to="catalog?filters[kind]=component&filters[spec.type]=library"
   />
   ```

2. **Entity Data Was Incomplete** ❌
   - **Services**: Had 2 service entities ✅
   - **Websites**: Had 3 website entities ✅
   - **Libraries**: Had 0 library entities ❌ (This was the problem)

#### **Understanding Backstage Entity Structure** 📚

**Critical Distinction:**
- **Kind** = Broad category (Component, API, System, Domain)
- **Type** = Subtype within a kind (service, library, website are all Component types)

**Entity Hierarchy:**
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component          # ← This is the KIND
metadata:
  name: my-service
spec:
  type: service          # ← This is the TYPE
```

#### **Solution Implementation** 🛠️

##### **Step 1: Add Missing Library Entities**
Added library-type components to `examples/entities.yaml`:

```yaml
# Library component to demonstrate library filtering
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: ui-components-lib
  tags: ['library', 'react', 'typescript', 'components']
  annotations:
    security.company.com/tier: silver
spec:
  type: library           # ← Key: type=library for filtering
  lifecycle: production
  owner: guests
  system: examples
---
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: utils-library
  tags: ['library', 'javascript', 'utilities', 'common']
  annotations:
    security.company.com/tier: bronze
spec:
  type: library           # ← Key: type=library for filtering
  lifecycle: experimental
  owner: guests
  system: examples
```

##### **Step 2: Verify Entity Type Distribution**
After adding libraries, the entity breakdown became:

- **Services** (2 entities): `payment-service`, `test-service` ✅
- **Websites** (3 entities): `example-website`, `user-dashboard`, `legacy-app` ✅  
- **Libraries** (2 entities): `ui-components-lib`, `utils-library` ✅
- **Systems** (1 entity): `examples` ✅
- **APIs** (1 entity): `example-grpc-api` ✅

##### **Step 3: Test All Sidebar Filters**
Verified each sidebar navigation link works correctly:

```typescript
// All these filters now return results:
"catalog?filters[kind]=component&filters[spec.type]=service"    // 2 results
"catalog?filters[kind]=component&filters[spec.type]=website"    // 3 results  
"catalog?filters[kind]=component&filters[spec.type]=library"    // 2 results
"catalog?filters[kind]=system"                                  // 1 result
"catalog?filters[kind]=domain"                                  // 0 results (none exist)
```

#### **Key Learnings for Fresh Installation** 📖

##### **1. Entity Data Requirements**
For sidebar filtering to work properly, you need actual entities with the corresponding types:

```yaml
# Required entity types for sidebar navigation:
spec:
  type: service    # For "Services" filter to work
  type: website    # For "Websites" filter to work  
  type: library    # For "Libraries" filter to work
```

##### **2. Minimal Entity Requirements**
For a complete demo catalog, include at least:
- **1+ service** type Component
- **1+ website** type Component
- **1+ library** type Component  
- **1+ System** entity
- **1+ API** entity

##### **3. Testing Sidebar Navigation**
After adding entities, test each sidebar link:
1. Click "Services" → Should show service-type components
2. Click "Websites" → Should show website-type components
3. Click "Libraries" → Should show library-type components
4. Click "Systems" → Should show system entities
5. Click "Domains" → Should show domain entities (if any exist)

#### **Files Modified for Fresh Installation** 📁

##### **File**: `examples/entities.yaml` ✅
```yaml
# Add these library entities for complete sidebar filtering:
---
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: ui-components-lib
  tags: ['library', 'react', 'typescript', 'components']
  annotations:
    security.company.com/tier: silver
spec:
  type: library
  lifecycle: production
  owner: guests
  system: examples
---
apiVersion: backstage.io/v1alpha1  
kind: Component
metadata:
  name: utils-library
  tags: ['library', 'javascript', 'utilities', 'common']
  annotations:
    security.company.com/tier: bronze
spec:
  type: library
  lifecycle: experimental
  owner: guests
  system: examples
```

#### **Fresh Installation Checklist** ✅

For reproducing complete sidebar functionality in a new Backstage installation:

1. **✅ Configure Sidebar Navigation** (already done in Root.tsx)
2. **✅ Add Diverse Entity Types** to catalog:
   - Service components (`spec.type: service`)
   - Website components (`spec.type: website`) 
   - Library components (`spec.type: library`)
   - System entities (`kind: System`)
   - API entities (`kind: API`)
3. **✅ Test Each Filter** works and returns expected results
4. **✅ Verify Entity Counts** match expectations

#### **Troubleshooting Guide** 🔧

**If sidebar filters return no results:**

1. **Check entity data**: Verify you have entities with the required types
2. **Check entity loading**: Ensure entities are loaded in catalog
3. **Check filter URLs**: Verify sidebar links have correct filter parameters
4. **Check entity validation**: Ensure YAML is valid and entities registered

**Common Issues:**
- **Empty results**: Missing entities with required types (add them)
- **Wrong filter URL**: Check sidebar link configuration
- **Entity not loading**: Check YAML syntax and catalog registration

##### **2. Proper Column Customization Pattern** 🔧
```typescript
// Correct approach using CatalogTableColumnsFunc
const myColumnsFunc: CatalogTableColumnsFunc = entityListContext => {
  if (entityListContext.filters.kind?.value === 'user') {
    return [
      ...CatalogTable.defaultColumnsFunc(entityListContext),
      createCustomColumn(),
    ];
  }
  return CatalogTable.defaultColumnsFunc(entityListContext);
};

// Usage in App.tsx
<CatalogIndexPage columns={myColumnsFunc} />
```

##### **3. TypeScript Interfaces Required** 📐
- `CatalogTableColumnsFunc`: Function type for defining columns
- `TableColumn<CatalogTableRow>`: Column definition interface
- `CatalogTableRow`: Row data type containing entity information

#### **Documentation Created**:

##### **Comprehensive Guide**: [CATALOG-CUSTOMIZATION-GUIDE.md](./CATALOG-CUSTOMIZATION-GUIDE.md)
Complete documentation covering:
- All 6 customization approaches with code examples
- TypeScript interfaces and best practices
- Common use cases (Security Rating, Team Health, AWS Resources)
- Troubleshooting guide for common issues
- Performance considerations and testing strategies

#### **Lessons Learned**:

##### **❌ What Caused the White Screen Issue**:
1. **Incorrect API Usage**: Used direct table manipulation instead of `CatalogTableColumnsFunc`
2. **Missing Type Safety**: Bypassed Backstage's TypeScript interfaces
3. **Component Structure**: Created custom catalog page without proper context providers

##### **✅ Correct Approach for Future Implementation**:
1. **Use Official APIs**: Leverage `CatalogTable.defaultColumnsFunc()` and proper column creation
2. **Preserve Type Safety**: Follow Backstage's TypeScript patterns
3. **Incremental Customization**: Start with simple pagination/filters before complex columns
4. **Test Thoroughly**: Verify each customization step before proceeding

#### **Ready for Future Implementation**:

The comprehensive guide now provides the proper foundation for implementing:

1. **Security Rating Column** using official column customization APIs
2. **AWS Resource Type Filters** using predicate query syntax  
3. **Team Health Dashboard** with proper TypeScript interfaces

#### **Files Created**:
- `CATALOG-CUSTOMIZATION-GUIDE.md` (NEW - Complete customization reference)

#### **Current Status**:
- ✅ **Catalog Working**: Original catalog functionality restored
- ✅ **Research Complete**: All official customization approaches documented
- ✅ **Best Practices**: TypeScript patterns and troubleshooting guide ready
- ✅ **Implementation Ready**: Proper foundation for future customizations

#### **Next Steps Available**:
1. **Security Column Implementation**: Using proper `CatalogTableColumnsFunc` approach
2. **AWS Filter Implementation**: Using predicate query syntax for metadata filtering
3. **Team Dashboard**: Custom columns for team health metrics

---

#### 📝 Sidebar Customization Overview

Based on [Backstage Sidebar Documentation](https://backstage.io/docs/conf/user-interface/sidebar), sidebar customization involves modifying the `Root.tsx` component to add, remove, or reorganize navigation items.

#### **Initial Sidebar Structure** (`packages/app/src/components/Root/Root.tsx`):
- **Search Group**: Search functionality
- **Menu Group**: Main navigation items
  - Home (Catalog)
  - My Groups 
  - APIs
  - Docs
  - Create...
- **Settings Group**: User settings and notifications

#### **Available Customization Options**:
1. **SidebarItem**: Basic navigation items with icons
2. **SidebarSubmenu**: Nested menu structures 
3. **SidebarSubmenuItem**: Items within submenus
4. **SidebarDivider**: Visual separators
5. **SidebarGroup**: Grouped sections
6. **SidebarSpace**: Flexible spacing

#### **Sidebar Enhancement with Submenus - COMPLETED ✅**:

##### **1. Import Required Components and Icons**
```typescript
import {
  // ... existing imports
  SidebarSubmenu,
  SidebarSubmenuItem,
} from '@backstage/core-components';
import { useApp } from '@backstage/core-plugin-api';
// Additional icons for submenus
import StorageIcon from '@material-ui/icons/Storage';
import ComputerIcon from '@material-ui/icons/Computer';
import NetworkIcon from '@material-ui/icons/NetworkCheck';
import SecurityIcon from '@material-ui/icons/Security';
import MoneyIcon from '@material-ui/icons/AttachMoney';
import CodeIcon from '@material-ui/icons/Code';
import BugReportIcon from '@material-ui/icons/BugReport';
import TimelineIcon from '@material-ui/icons/Timeline';
import BuildIcon from '@material-ui/icons/Build';
```

##### **2. Convert Root Component to Function Component**
```typescript
export const Root = ({ children }: PropsWithChildren<{}>) => {
  const app = useApp();
  
  return (
    <SidebarPage>
      <Sidebar>
        {/* Sidebar content */}
      </Sidebar>
      {children}
    </SidebarPage>
  );
};
```

##### **3. Catalog Home Submenu**
```typescript
<SidebarItem icon={HomeIcon} to="catalog" text="Home">
  <SidebarSubmenu title="Catalog">
    <SidebarSubmenuItem
      title="All Components"
      to="catalog?filters[kind]=component"
      icon={useApp().getSystemIcon('kind:component')}
    />
    <SidebarSubmenuItem
      title="Services"
      to="catalog?filters[kind]=component&filters[spec.type]=service"
      icon={BuildIcon}
    />
    <SidebarSubmenuItem
      title="Websites"
      to="catalog?filters[kind]=component&filters[spec.type]=website"
      icon={ComputerIcon}
    />
    <SidebarSubmenuItem
      title="Libraries"
      to="catalog?filters[kind]=component&filters[spec.type]=library"
      icon={CodeIcon}
    />
    <SidebarSubmenuItem
      title="Systems"
      to="catalog?filters[kind]=system"
      icon={useApp().getSystemIcon('kind:system')}
    />
    <SidebarSubmenuItem
      title="Domains"
      to="catalog?filters[kind]=domain"
      icon={useApp().getSystemIcon('kind:domain')}
    />
  </SidebarSubmenu>
</SidebarItem>
```

##### **4. AWS Resources Submenu**
```typescript
<SidebarItem icon={CloudIcon} to="aws-resources" text="AWS Resources">
  <SidebarSubmenu title="AWS Services">
    <SidebarSubmenuItem
      title="Compute (EC2, Lambda)"
      to="aws-resources#compute"
      icon={ComputerIcon}
    />
    <SidebarSubmenuItem
      title="Storage (S3, EBS)"
      to="aws-resources#storage"
      icon={StorageIcon}
    />
    <SidebarSubmenuItem
      title="Networking (VPC, Route53)"
      to="aws-resources#networking"
      icon={NetworkIcon}
    />
    <SidebarSubmenuItem
      title="Security (IAM, KMS)"
      to="aws-resources#security"
      icon={SecurityIcon}
    />
    <SidebarSubmenuItem
      title="Cost & Billing"
      to="aws-resources#billing"
      icon={MoneyIcon}
    />
    <SidebarSubmenuItem
      title="Monitoring (CloudWatch)"
      to="aws-resources#monitoring"
      icon={TimelineIcon}
    />
  </SidebarSubmenu>
</SidebarItem>
```

##### **5. Documentation Submenu**
```typescript
<SidebarItem icon={LibraryBooks} to="docs" text="Docs">
  <SidebarSubmenu title="Documentation">
    <SidebarSubmenuItem
      title="Getting Started"
      to="docs?filters[tags]=getting-started"
      icon={LibraryBooks}
    />
    <SidebarSubmenuItem
      title="API Docs"
      to="docs?filters[tags]=api"
      icon={ExtensionIcon}
    />
    <SidebarSubmenuItem
      title="Architecture"
      to="docs?filters[tags]=architecture"
      icon={BuildIcon}
    />
    <SidebarSubmenuItem
      title="Best Practices"
      to="docs?filters[tags]=best-practices"
      icon={TimelineIcon}
    />
  </SidebarSubmenu>
</SidebarItem>
```

##### **6. Create Actions Submenu**
```typescript
<SidebarItem icon={CreateComponentIcon} to="create" text="Create...">
  <SidebarSubmenu title="Create New">
    <SidebarSubmenuItem
      title="Component from Template"
      to="create"
      icon={CreateComponentIcon}
    />
    <SidebarSubmenuItem
      title="Register Existing Component"
      to="catalog-import"
      icon={BuildIcon}
    />
    <SidebarSubmenuItem
      title="Create Documentation"
      to="docs/create"
      icon={LibraryBooks}
    />
  </SidebarSubmenu>
</SidebarItem>
```

#### **Features Implemented**:
- **Expandable Navigation**: Click on items to reveal submenus
- **Filtered Views**: Direct links to pre-filtered catalog views
- **Icon Consistency**: Each submenu item has relevant icons
- **Smart Organization**: Related items grouped under parent categories
- **System Icons**: Uses Backstage's built-in system icons for entity types
- **Deep Linking**: Submenus can link to specific sections with hash fragments

#### **Files Modified**:
- `packages/app/src/components/Root/Root.tsx` (Complete sidebar restructuring with submenus)

#### **AWS Resources Page Implementation - COMPLETED ✅**:
Created a comprehensive AWS Resources page with service cards, documentation links, and user group information.

#### **Page Features**:
1. **AWS Service Cards**: EC2, S3, Lambda, VPC, IAM, CloudFormation
   - Each card shows description, category, and action buttons
   - Direct links to AWS Documentation and Console
   - Hover effects with smooth animations

2. **Quick Links Section**: 
   - AWS Well-Architected Framework
   - AWS Architecture Center
   - AWS Pricing Calculator
   - AWS Service Health Dashboard

3. **AWS User Group Ensenada Section**:
   - Community information and benefits
   - Contact information for local meetups
   - Professional networking opportunities

#### **Technical Implementation**:
- **New Route**: `/aws-resources` added to App.tsx
- **Custom Component**: `AwsResourcesPage.tsx` with Material-UI styling
- **AWS Branding**: Orange AWS colors (#FF9900) with gradient headers
- **Responsive Design**: Grid layout adapts to screen sizes
- **External Links**: Direct integration with AWS services

#### **Files Created**:
- `packages/app/src/components/AwsResourcesPage/AwsResourcesPage.tsx` (NEW)
- `packages/app/src/components/AwsResourcesPage/index.ts` (NEW)

#### **Files Modified**:
- `packages/app/src/App.tsx` (Added route and import)
- `packages/app/src/components/Root/Root.tsx` (Updated sidebar link to new page)

#### **Current Sidebar Structure (With Submenus)**:
- **Search Group**: Search functionality
- **Menu Group**: Main navigation items
  - **Home (Catalog)** → Expandable submenu with:
    - All Components
    - Services
    - Websites
    - Libraries
    - Systems
    - Domains
  - **My Groups** 
  - **AWS Resources** → Expandable submenu with:
    - Compute (EC2, Lambda)
    - Storage (S3, EBS)
    - Networking (VPC, Route53)
    - Security (IAM, KMS)
    - Cost & Billing
    - Monitoring (CloudWatch)
  - **APIs**
  - **Docs** → Expandable submenu with:
    - Getting Started
    - API Docs
    - Architecture
    - Best Practices
  - **Create...** → Expandable submenu with:
    - Component from Template
    - Register Existing Component
    - Create Documentation
- **Settings Group**: User settings and notifications

#### **AWS Resources Page Content**:
- **Header**: Orange gradient with welcome message
- **Service Grid**: 6 core AWS services with icons and descriptions
- **Quick Access**: One-click links to essential AWS resources
- **Community Info**: Local AWS User Group details and contact

### 4. 📚 TechDocs Integration - COMPLETED ✅
**Status**: 🎯 COMPLETED  
**Time**: 45 minutes total
**URL**: http://localhost:7007/docs/default/component/my-first-app

#### 📝 TechDocs Integration Overview

TechDocs enables centralized documentation management within Backstage, integrating directly with GitHub repositories to automatically build and serve documentation using MkDocs.

#### **Initial Challenge: Docker Socket Error**
```
error: Failed to generate docs from /tmp/backstage-4VCECQ into /tmp/techdocs-tmp-N80SLF; 
caused by Error: This operation requires Docker. Docker does not appear to be available. 
Docker.ping() failed with; caused by Error: connect ENOENT /var/run/docker.sock
```

#### **Root Cause Analysis**:
1. **TechDocs Generator Configuration**: Initially set to `runIn: 'docker'`
2. **Missing MkDocs Dependencies**: Container lacked Python MkDocs installation
3. **External Directory Access**: Local file references couldn't be resolved in container
4. **Docker-in-Docker Issue**: Container couldn't access host Docker socket

#### **SOLUTION 1: Fix TechDocs Configuration** ✅

**File**: `app-config.yaml`
```yaml
techdocs:
  builder: 'local' # Alternatives - 'external'
  generator:
    runIn: 'local' # Changed from 'docker' to 'local'
  publisher:
    type: 'local' # Alternatives - 'googleGcs' or 'awsS3'
```

#### **SOLUTION 2: Install MkDocs in Docker Container** ✅

**File**: `packages/backend/Dockerfile`
```dockerfile
# Install isolate-vm dependencies, these are needed by the @backstage/plugin-scaffolder-backend.
# Also install pip for MkDocs dependencies needed by TechDocs
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && \
    apt-get install -y --no-install-recommends python3 python3-pip g++ build-essential && \
    rm -rf /var/lib/apt/lists/*

# Install MkDocs and required plugins for TechDocs
RUN pip3 install --no-cache-dir --break-system-packages mkdocs-techdocs-core
```

**Critical Fix**: Use `--break-system-packages` to bypass Debian 12 managed Python environment restrictions.

#### **SOLUTION 3: Configure GitHub-Based Documentation** ✅

**Challenge**: Backstage initially couldn't access local file system references from within Docker container.

**Fix**: Switch from local file references to GitHub URL references.

**File**: `app-config.yaml` (Catalog Location)
```yaml
catalog:
  locations:
    # My First App - GitHub repository with TechDocs
    - type: url
      target: https://github.com/aparasxidis/my-first-app/blob/main/catalog-info.yaml
```

**File**: `/home/alonso/git/personal/my-first-app/catalog-info.yaml`
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: "my-first-app"
  title: "My First App"
  description: "A simple Node.js application to demonstrate TechDocs integration"
  annotations:
    backstage.io/techdocs-ref: url:https://github.com/aparasxidis/my-first-app
spec:
  type: service
  owner: user:guest
  lifecycle: experimental
```

#### **SOLUTION 4: Create Complete MkDocs Structure** ✅

**Repository Structure Created**:
```
my-first-app/
├── catalog-info.yaml    # Backstage catalog definition
├── mkdocs.yml          # MkDocs configuration
├── package.json        # Node.js dependencies
├── index.js           # Main application file
└── docs/              # Documentation source
    ├── index.md       # Overview and introduction
    ├── getting-started.md  # User onboarding guide
    ├── api.md         # Technical API reference
    └── development.md # Development and contribution guide
```

**File**: `mkdocs.yml`
```yaml
site_name: 'My First App'
nav:
  - Introduction: index.md
  - Getting Started: getting-started.md
  - API Reference: api.md
  - Development: development.md
plugins:
  - techdocs-core
```

**File**: `docs/index.md` (Sample)
```markdown
# My First App

Welcome to the documentation for **My First App** - a simple Node.js application that demonstrates TechDocs integration with Backstage.

## Overview

This application serves as an example of how to:
- Set up TechDocs documentation for your repositories
- Integrate with Backstage for centralized documentation
- Follow documentation best practices

## Features

- Simple Node.js console application
- Integrated with Backstage catalog
- Comprehensive documentation using MkDocs
- AWS User Group Ensenada example project
```

#### **Implementation Steps Summary**:

1. **✅ Fixed TechDocs Configuration** 
   - Changed generator from 'docker' to 'local' mode
   - Enabled local MkDocs processing

2. **✅ Installed MkDocs Dependencies**
   - Added Python3 and pip to Dockerfile
   - Installed mkdocs-techdocs-core package with system override

3. **✅ Configured GitHub Integration**
   - Updated catalog to use GitHub URL instead of local file path
   - Set techdocs-ref annotation to GitHub repository URL

4. **✅ Created Documentation Structure**
   - Built complete MkDocs configuration
   - Created 4 comprehensive documentation pages
   - Committed and pushed changes to GitHub

5. **✅ Rebuilt and Deployed**
   - Rebuilt Docker image with MkDocs support
   - Restarted Backstage containers
   - Verified documentation generation

#### **Critical Fixes Applied**:

1. **Debian Python Environment**: Used `--break-system-packages` flag
2. **Docker Build Context**: Switched to GitHub URLs instead of local paths  
3. **TechDocs Mode**: Changed from 'docker' to 'local' generator
4. **Dependencies**: Installed complete mkdocs-techdocs-core package

#### **Files Modified**:
- `app-config.yaml` (TechDocs configuration + catalog location)
- `packages/backend/Dockerfile` (MkDocs installation)
- `/home/alonso/git/personal/my-first-app/catalog-info.yaml` (GitHub URL annotation)
- `/home/alonso/git/personal/my-first-app/mkdocs.yml` (NEW - MkDocs config)
- `/home/alonso/git/personal/my-first-app/docs/` (NEW - Documentation files)

#### **Working TechDocs Features**:
- ✅ **Automatic Documentation Building**: Fetches from GitHub and builds locally
- ✅ **MkDocs Integration**: Full support for Markdown with plugins
- ✅ **Navigation Structure**: Table of contents with 4 documentation sections
- ✅ **AWS Branding**: Consistent with AWS User Group Ensenada theme
- ✅ **Search Functionality**: Built-in search across all documentation
- ✅ **Mobile Responsive**: Material theme with responsive design
- ✅ **External Repository Support**: Works with any GitHub repository

#### **Error Resolution Timeline**:
1. **Docker Socket Error** → Fixed by changing to 'local' mode
2. **Missing MkDocs** → Fixed by installing mkdocs-techdocs-core
3. **Python Environment** → Fixed with --break-system-packages flag
4. **File Path Access** → Fixed by switching to GitHub URLs
5. **Container Rebuild** → Fixed by docker-compose build + restart

#### **TechDocs Access**:
- **Catalog View**: http://localhost:7007/catalog
- **Component View**: http://localhost:7007/catalog/default/component/my-first-app
- **Documentation**: http://localhost:7007/docs/default/component/my-first-app

### 5. 🛠️ Software Templates Integration - COMPLETED ✅
**Status**: 🎯 COMPLETED  
**Time**: 50 minutes total
**URL**: http://localhost:7007/create

#### 📝 Software Templates Overview

Software Templates in Backstage enable developers to quickly scaffold new projects with standardized configurations, best practices, and organizational conventions. This implementation showcases AWS infrastructure deployment using Terraform.

#### **Challenge: Template Discovery Issues**
Initial template creation faced several discovery and visibility challenges that required systematic troubleshooting.

#### **SOLUTION 1: Infrastructure Repository Setup** ✅

**Repository Created**: https://github.com/aparasxidis/infrastructure

**Complete Terraform Configuration**:
```hcl
# main.tf - Secure S3 bucket with best practices
resource "aws_s3_bucket" "app_bucket" {
  bucket = "${var.project_name}-${var.environment}-${random_id.bucket_suffix.hex}"
}

resource "aws_s3_bucket_versioning" "app_bucket_versioning" {
  bucket = aws_s3_bucket.app_bucket.id
  versioning_configuration {
    status = var.enable_versioning ? "Enabled" : "Suspended"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "app_bucket_encryption" {
  bucket = aws_s3_bucket.app_bucket.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
    bucket_key_enabled = true
  }
}
```

**Security Features Implemented**:
- ✅ **Public Access Blocked**: All public access disabled by default
- ✅ **Server-side Encryption**: AES256 encryption enabled
- ✅ **Resource Tagging**: Comprehensive tagging strategy
- ✅ **Lifecycle Management**: Automatic cleanup of old versions
- ✅ **Random Naming**: Globally unique bucket names with suffix

#### **SOLUTION 2: Backstage Template Creation** ✅

**File**: `/templates/aws-s3-bucket/template.yaml`
```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: aws-s3-bucket-template
  title: AWS S3 Bucket Infrastructure
  description: Create a secure AWS S3 bucket with Terraform infrastructure as code
  tags:
    - aws
    - s3
    - terraform
    - infrastructure
spec:
  owner: user:guest
  type: infrastructure
  parameters:
    - title: Project Information
      required:
        - project_name
        - owner_email
      properties:
        project_name:
          title: Project Name
          type: string
          pattern: '^[a-z0-9-]+$'
        owner_email:
          title: Owner Email
          type: string
          format: email
```

**Interactive Form Features**:
- ✅ **Project Configuration**: Name, description, owner validation
- ✅ **AWS Region Selection**: Dropdown with 10 major AWS regions
- ✅ **Environment Options**: Dev, staging, production environments
- ✅ **S3 Customization**: Versioning and lifecycle management toggles
- ✅ **Repository Setup**: GitHub URL picker with validation

#### **SOLUTION 3: Catalog Configuration** ✅

**Challenge**: Templates weren't being discovered by Backstage catalog.

**File**: `app-config.yaml` (Catalog Rules Fix)
```yaml
catalog:
  rules:
    - allow: [Component, System, API, Resource, Location, Template]  # Added Template
  locations:
    # AWS S3 Bucket Infrastructure Template
    - type: file
      target: ../../templates/aws-s3-bucket/template.yaml
      rules:
        - allow: [Template]
```

**Critical Discovery**: Main catalog rules must include `Template` entity type for template processing.

#### **SOLUTION 4: Docker Integration Fix** ✅

**Major Issue**: Templates directory not included in Docker build.

**File**: `packages/backend/Dockerfile`
```dockerfile
# This will include the examples, if you don't need these simply remove this line
COPY --chown=node:node examples ./examples

# Copy software templates directory  
COPY --chown=node:node templates ./templates  # ← CRITICAL FIX
```

**Problem Resolution**:
1. **Issue**: Container showed `/app/templates/aws-s3-bucket/: No such file or directory`
2. **Cause**: Dockerfile only copied `examples` directory, not `templates`
3. **Fix**: Added explicit COPY instruction for templates directory
4. **Verification**: Template files now accessible at `/app/templates/aws-s3-bucket/template.yaml`

#### **Template Workflow Implementation**:

**Step 1: Parameter Collection**
- Project name validation (lowercase, hyphens only)
- Email format validation for ownership
- AWS region selection with friendly names
- Environment selection (dev/staging/prod)
- S3 feature toggles (versioning, lifecycle)

**Step 2: Code Generation**
```yaml
steps:
  - id: fetch-base
    name: Fetch Infrastructure Template
    action: fetch:template
    input:
      url: https://github.com/aparasxidis/infrastructure
      values:
        project_name: ${{ parameters.project_name }}
        aws_region: ${{ parameters.aws_region }}
        environment: ${{ parameters.environment }}

  - id: create-tfvars
    name: Create Terraform Variables File
    action: fs:write
    input:
      path: terraform.tfvars
      content: |
        aws_region = "${{ parameters.aws_region }}"
        project_name = "${{ parameters.project_name }}"
        environment = "${{ parameters.environment }}"
```

**Step 3: Repository Creation**
- GitHub repository creation with standardized structure
- Automatic README generation with project-specific content
- Catalog registration for Backstage tracking
- Terraform configuration with user parameters

**Step 4: Integration & Links**
- Backstage catalog registration
- GitHub repository links
- AWS Console direct links
- Next steps documentation

#### **Template Features Delivered**:

✅ **Interactive User Experience**:
- Form validation and helpful hints
- Dropdown selections for regions and environments
- Boolean toggles for optional features
- Email validation for ownership tracking

✅ **Generated Repository Contents**:
- Complete Terraform infrastructure code
- Customized `terraform.tfvars` file
- Project-specific README with instructions
- Backstage `catalog-info.yaml` integration
- Security-focused `.gitignore` file

✅ **AWS Integration Ready**:
- Multi-region deployment support
- Environment-specific naming conventions
- Security best practices implementation
- Cost optimization through lifecycle policies

✅ **Developer Experience**:
- Clear deployment instructions
- AWS CLI prerequisites documentation
- Terraform workflow guidance
- Troubleshooting section

#### **Critical Fixes Applied**:

1. **Catalog Entity Discovery**: Added `Template` to allowed entity types
2. **Docker Build Context**: Included templates directory in container
3. **File Path Resolution**: Ensured correct relative paths from backend
4. **Template Validation**: Proper YAML structure and required fields

#### **Files Modified for Templates**:
- `app-config.yaml` (Catalog rules and template location)
- `packages/backend/Dockerfile` (Templates directory copy)
- `templates/aws-s3-bucket/template.yaml` (NEW - Template definition)
- Infrastructure repository: Complete Terraform setup

#### **Template Access and Usage**:
- **Creation Page**: http://localhost:7007/create
- **Template Visible**: "AWS S3 Bucket Infrastructure" card displayed
- **Form Completion**: 6-step interactive configuration
- **Repository Generation**: Automatic GitHub repo creation
- **Deployment Ready**: Complete Terraform infrastructure

#### **CRITICAL DISCOVERY: Production Config Override** ⚠️

**Issue**: Templates working locally but not in production Docker environment.

**Root Cause**: `app-config.production.yaml` **completely overrides** catalog locations from `app-config.yaml` when running Docker.

**Solution**: 
```yaml
# app-config.production.yaml
catalog:
  locations:
    # Local example template
    - type: file
      target: ./examples/template/template.yaml
      rules:
        - allow: [Template]
    
    # AWS S3 Bucket Template - Must be added here for production!
    - type: file
      target: ./examples/s3-template/template.yaml
      rules:
        - allow: [Template]
```

**Key Lesson**: Always check both config files when using production Docker setup. The production config file takes precedence and completely replaces (doesn't merge) catalog locations.

#### **Error Resolution Timeline**:
1. **Template Not Visible** → Fixed catalog rules configuration
2. **File Not Found** → Fixed Docker template directory inclusion  
3. **Path Resolution** → Verified relative paths from backend context
4. **Template Discovery** → Confirmed scaffolder action enablement
5. **Production Config Override** → Added templates to app-config.production.yaml ✅

#### **Business Value Demonstrated**:
- **Infrastructure Standardization**: Consistent AWS resource deployment
- **Security by Default**: Encrypted, private S3 buckets with lifecycle management
- **Developer Self-Service**: No infrastructure team bottleneck
- **Compliance**: Standardized tagging and naming conventions
- **Cost Management**: Automatic lifecycle policies and resource tracking

---

## 🔧 ESSENTIAL BUILD & DEPLOYMENT PROCESS

### Docker Configuration Requirements
```yaml
# docker-compose.prod.yaml - MUST build from source
build:
  context: .
  dockerfile: packages/backend/Dockerfile
# DO NOT use: image: backstage
```

### Complete Build Process
```bash
# 1. Install dependencies
yarn install

# 2. Build frontend with customizations
yarn build:all

# 3. Build backend for Docker
yarn build:backend  

# 4. Build and start Docker containers
docker-compose -f docker-compose.prod.yaml up --build -d

# 5. Verify deployment
curl http://localhost:7007
```

### File Verification Checklist
- [ ] `packages/app/public/index.html` includes CSS link
- [ ] `packages/app/public/custom-styles.css` exists
- [ ] `packages/app/src/themes.ts` has proper theme configuration
- [ ] `packages/app/src/App.tsx` uses UnifiedThemeProvider
- [ ] `docker-compose.prod.yaml` builds from source
- [ ] `app-config.yaml` has TechDocs configured with `runIn: 'local'`
- [ ] `packages/backend/Dockerfile` includes MkDocs installation
- [ ] GitHub repository has `catalog-info.yaml` with `backstage.io/techdocs-ref` annotation
- [ ] GitHub repository has `mkdocs.yml` configuration
- [ ] GitHub repository has `docs/` directory with markdown files
- [ ] `app-config.yaml` catalog rules include `Template` entity type
- [ ] `packages/backend/Dockerfile` copies `templates` directory
- [ ] `templates/aws-s3-bucket/template.yaml` exists with valid template configuration
- [ ] Infrastructure repository has complete Terraform configuration
- [ ] Software Template visible at http://localhost:7007/create

---

## 🚫 WHAT NOT TO DO (Failed Approaches)

### ❌ Aggressive CSS Overrides
- **Problem**: Hides sidebar, header, navigation elements
- **User Feedback**: "i still dont see the left sided bar and top left logo"
- **Lesson**: Never use catch-all selectors that affect core UI

### ❌ Complex JavaScript Theme Providers  
- **Problem**: Causes white screen crashes
- **User Feedback**: "I still see only white, the normal landing page is not there"
- **Lesson**: Use simple theme objects, not complex custom Providers

### ❌ Button Text Invisibility
- **Problem**: Purple buttons with white text became unreadable
- **User Feedback**: "I cannot see the white letters of CREATE button"
- **Lesson**: Always test text contrast and readability

### ❌ Pre-built Docker Images
- **Problem**: Changes not included in final deployment  
- **Lesson**: Always build from source with proper dockerfile

---

## 📋 FUTURE CUSTOMIZATION ROADMAP

### Next Planned Customizations:
1. **Team Health Plugin** - Custom plugin with forms and API
2. **External Service Integration** - Weather/status API integration  
3. **Custom Entity Page Sections** - Extended catalog functionality

### Time Estimates:
- Custom Plugin: 45-60 minutes
- External Integration: 25-35 minutes  
- Entity Page Customization: 20-30 minutes

---

## 🎯 Business Value Demonstrated

1. **Rapid Branding** - 60 minutes to complete custom theme and logo
2. **Dashboard Creation** - 25 minutes for executive metrics dashboard
3. **Sidebar Customization** - 35 minutes for AWS Resources page and navigation
4. **Documentation Platform** - 45 minutes for complete TechDocs integration
5. **Infrastructure Templates** - 50 minutes for AWS S3 deployment automation
6. **Professional UI** - Modern, consistent interface maintained
7. **AI-Assisted Development** - Iterative feedback-driven customization
8. **Docker Deployment** - Production-ready containerized deployment
9. **Community Hub** - Centralized AWS resources and user group information
10. **Knowledge Management** - GitHub-integrated documentation system
11. **Developer Self-Service** - Infrastructure provisioning without bottlenecks

**Total Time**: 215 minutes for complete platform transformation with documentation, branding, templates, and functional customization

---

## 📚 Backstage Catalog Customization Guide

*Reference: [Official Backstage Catalog Customization Documentation](https://backstage.io/docs/features/software-catalog/catalog-customization)*

After encountering issues with catalog customization implementation, comprehensive research was conducted on the official Backstage catalog customization approaches. This section documents all findings and best practices for future reference.

### Overview of Customization Approaches

The Backstage catalog can be customized in several ways:

1. **Pagination** - Enable paginated table view
2. **Initial Filter/Kind Selection** - Set default filters and entity kinds 
3. **Column Customization** - Add, modify, or remove table columns
4. **Action Customization** - Add custom actions to catalog entries
5. **Filter Customization** - Create custom filters and remove default ones
6. **Advanced Customization** - Build fully custom catalog pages

### 1. Pagination

**Added in**: v1.21.0

Enable pagination to handle large numbers of entities efficiently.

#### Basic Implementation:
```typescript
<CatalogIndexPage pagination />
```

#### Advanced Configuration:
```typescript
<CatalogIndexPage 
  pagination={{ 
    mode: 'offset',  // or 'cursor' 
    limit: 50        // entities per page
  }} 
/>
```

### 2. Initial Filter and Kind Selection

Control which entities are shown by default when users visit the catalog.

#### Initially Selected Filter:
```typescript
// Options: "owned", "starred", "all"
<CatalogIndexPage initiallySelectedFilter="all" />
```

#### Initially Selected Kind:
```typescript
// Set default entity kind (e.g., "domain", "system", "component")
<CatalogIndexPage initiallySelectedFilter="owned" initialKind="domain" />
```

### 3. Column Customization

**Most Common Customization**: Add custom columns to display entity-specific information.

#### Key TypeScript Interfaces:
- `CatalogTableColumnsFunc`: Function type for defining columns
- `TableColumn<CatalogTableRow>`: Column definition interface
- `CatalogTableRow`: Row data type containing entity information

#### Adding a Column to Existing Kind (User Example):

```typescript
import { CatalogTable, CatalogTableColumnsFunc } from '@backstage/plugin-catalog';
import { TableColumn, CatalogTableRow } from '@backstage/plugin-catalog-react';
import { OverflowTooltip } from '@backstage/core-components';

// Create custom column function
const createUserEmailColumn = (): TableColumn<CatalogTableRow> => ({
  title: 'User Email',
  field: 'entity.spec.profile.email',
  render: ({ entity }) => (
    <OverflowTooltip
      text={entity.spec?.profile?.['email'] || 'N/A'}
      placement="bottom-start"
    />
  ),
});

// Define columns function
const myColumnsFunc: CatalogTableColumnsFunc = entityListContext => {
  if (entityListContext.filters.kind?.value === 'user') {
    return [
      // Preserve existing columns
      ...CatalogTable.defaultColumnsFunc(entityListContext),
      // Add custom column
      createUserEmailColumn(),
    ];
  }
  // Return default columns for other kinds
  return CatalogTable.defaultColumnsFunc(entityListContext);
};

// Use in App.tsx
<Route 
  path="/catalog" 
  element={<CatalogIndexPage columns={myColumnsFunc} />} 
/>
```

#### Available Built-in Column Creation Methods:
- `CatalogTable.columns.createNameColumn()`
- `CatalogTable.columns.createOwnerColumn()`
- `CatalogTable.columns.createSystemColumn()`
- `CatalogTable.columns.createSpecTypeColumn()`
- `CatalogTable.columns.createSpecLifecycleColumn()`

### 4. Action Customization

Add custom actions (buttons) to catalog entries.

#### Requirements:
```bash
# Add required dependency
yarn add @mui/utils
```

#### Implementation:
```typescript
import { CatalogTable } from '@backstage/plugin-catalog';

const myActionsFunc = (entityListContext) => {
  // Define custom actions here
  return [
    // Custom action objects
  ];
};

<CatalogIndexPage actions={myActionsFunc} />
```

### 5. Filter Customization

#### Remove Default Filters:
```typescript
<CatalogIndexPage 
  filters={{
    kind: undefined,     // Remove kind filter
    type: undefined,     // Remove type filter  
    owners: undefined,   // Remove owners filter
    lifecycle: undefined // Remove lifecycle filter
  }}
/>
```

#### Custom Filters with Predicate Queries:

Backstage supports advanced filtering using predicate query syntax:

##### Logical Operators:
- `$all` - All conditions must match
- `$any` - Any condition must match  
- `$not` - Condition must not match

##### Value Operators:
- `$exists` - Field must exist
- `$in` - Value must be in array
- `$contains` - String field contains value

##### Example Predicate Queries:
```yaml
# Multiple conditions
filter:
  kind: component
  spec.type:
    $in: [service, website]

# Complex logic
filter:
  $all:
    - kind: component
    - $any:
        - spec.type: service
        - metadata.tags: 
            $contains: "backend"

# Negation
filter:
  $not:
    metadata.annotations:
      $exists: "deprecation-notice"
```

### 6. Advanced Customization

For complex customizations, create a fully custom catalog page using Backstage's building blocks:

#### Modular Components Available:
- `EntityListProvider` - Provides entity data context
- `CatalogFilterLayout` - Filter sidebar layout
- `EntityTable` - Table component
- `CatalogFilterPanel` - Individual filter panels

#### Custom Page Structure:
```typescript
import { 
  EntityListProvider, 
  CatalogFilterLayout,
  EntityTable 
} from '@backstage/plugin-catalog-react';

export const CustomCatalogPage = () => (
  <EntityListProvider>
    <CatalogFilterLayout>
      <CatalogFilterLayout.Filters>
        {/* Custom filters */}
      </CatalogFilterLayout.Filters>
      <CatalogFilterLayout.Content>
        <EntityTable columns={customColumnsFunc} />
      </CatalogFilterLayout.Content>
    </CatalogFilterLayout>
  </EntityListProvider>
);
```

### Best Practices for Catalog Customization

#### 1. Type Safety
Always use TypeScript interfaces and preserve type safety:
```typescript
const myColumnsFunc: CatalogTableColumnsFunc = (entityListContext) => {
  // Type-safe implementation
};
```

#### 2. Conditional Logic  
Use `entityListContext` to conditionally apply customizations:
```typescript
if (entityListContext.filters.kind?.value === 'specific-kind') {
  // Kind-specific customization
}
```

#### 3. Preserve Existing Functionality
Always include default columns when adding custom ones:
```typescript
return [
  ...CatalogTable.defaultColumnsFunc(entityListContext),
  customColumn(),
];
```

#### 4. Performance Considerations
- Use pagination for large entity sets
- Optimize custom column render functions
- Leverage built-in column creation methods

#### 5. Incremental Customization
Start with simple customizations and build complexity gradually:
1. Begin with pagination and initial filters
2. Add simple custom columns  
3. Implement custom filters
4. Build advanced custom pages if needed

### Common Use Cases

#### 1. Security Rating Column
Display security tiers using entity annotations:
```typescript
const createSecurityColumn = (): TableColumn<CatalogTableRow> => ({
  title: 'Security',
  field: 'entity.metadata.annotations["security.company.com/tier"]',
  render: ({ entity }) => {
    const tier = entity.metadata.annotations?.['security.company.com/tier'];
    return <SecurityBadge tier={tier} />;
  },
});
```

#### 2. Team Health Dashboard  
Show team-specific metrics:
```typescript
const createHealthColumn = (): TableColumn<CatalogTableRow> => ({
  title: 'Health Score',
  field: 'entity.metadata.annotations["team.company.com/health"]',
  render: ({ entity }) => {
    const score = entity.metadata.annotations?.['team.company.com/health'];
    return <HealthIndicator score={score} />;
  },
});
```

#### 3. AWS Resource Type Filters
Filter by AWS-specific metadata:
```typescript
const awsFilters = {
  'aws-service': {
    label: 'AWS Service',
    // Custom filter implementation
  },
  'aws-region': {
    label: 'AWS Region', 
    // Custom filter implementation
  }
};
```

### Troubleshooting Catalog Customizations

#### Common Issues:

1. **White Screen/Crashes**
   - Check TypeScript errors in column definitions
   - Verify all required imports are present
   - Ensure render functions handle undefined data

2. **Columns Not Appearing**
   - Confirm column function is properly typed
   - Check entityListContext.filters for correct conditions
   - Verify CatalogIndexPage receives columns prop

3. **Performance Issues**
   - Enable pagination for large datasets
   - Optimize custom render functions
   - Consider memoization for expensive computations

4. **Filter Not Working**
   - Validate predicate query syntax
   - Check entity data structure matches filter expectations
   - Ensure filter definitions are properly typed

### Lessons Learned from Implementation Attempt

#### ❌ What Caused Issues:
1. **Incorrect API Usage**: Used direct table manipulation instead of `CatalogTableColumnsFunc`
2. **Missing Type Safety**: Bypassed Backstage's TypeScript interfaces
3. **Component Structure**: Created custom catalog page without proper context providers

#### ✅ Correct Approach for Future Implementation:
1. **Use Official APIs**: Leverage `CatalogTable.defaultColumnsFunc()` and proper column creation
2. **Preserve Type Safety**: Follow Backstage's TypeScript patterns
3. **Incremental Customization**: Start with simple pagination/filters before complex columns
4. **Test Thoroughly**: Verify each customization step before proceeding

---

## 🔑 Key Success Factors

1. **Use Official Backstage APIs** - createUnifiedTheme, UnifiedThemeProvider
2. **Build from Source** - Never use pre-built Docker images for customization
3. **Incremental Changes** - Test each modification individually
4. **User Feedback Loop** - Real-time validation prevents broken UI
5. **Maintain Core Functionality** - Never hide essential navigation elements

---

*Documentation updated: December 6, 2025*  
*AI Assistant: Claude by Anthropic*  
*Backstage Version: Latest with Docker Compose*
