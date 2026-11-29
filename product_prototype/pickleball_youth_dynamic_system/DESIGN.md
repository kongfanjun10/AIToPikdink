---
name: Pickleball Youth Dynamic System
colors:
  surface: '#f9faf3'
  surface-dim: '#d9dbd4'
  surface-bright: '#f9faf3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4ed'
  surface-container: '#edefe8'
  surface-container-high: '#e7e9e2'
  surface-container-highest: '#e1e3dc'
  on-surface: '#191c18'
  on-surface-variant: '#404a36'
  inverse-surface: '#2e312d'
  inverse-on-surface: '#f0f1ea'
  outline: '#707a64'
  outline-variant: '#c0cab0'
  surface-tint: '#396a00'
  primary: '#396a00'
  on-primary: '#ffffff'
  primary-container: '#8ae62c'
  on-primary-container: '#356300'
  inverse-primary: '#82dd21'
  secondary: '#486641'
  on-secondary: '#ffffff'
  secondary-container: '#c7e9bb'
  on-secondary-container: '#4c6a45'
  tertiary: '#376b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#89e634'
  on-tertiary-container: '#336300'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#9dfb41'
  primary-fixed-dim: '#82dd21'
  on-primary-fixed: '#0d2000'
  on-primary-fixed-variant: '#2a5000'
  secondary-fixed: '#c9ecbe'
  secondary-fixed-dim: '#aed0a3'
  on-secondary-fixed: '#052105'
  on-secondary-fixed-variant: '#314e2c'
  tertiary-fixed: '#9cfb48'
  tertiary-fixed-dim: '#81dd2a'
  on-tertiary-fixed: '#0d2000'
  on-tertiary-fixed-variant: '#285000'
  background: '#f9faf3'
  on-background: '#191c18'
  surface-variant: '#e1e3dc'
  surface-canvas: '#F7F9F6'
  surface-card: '#FFFFFF'
  surface-tint-green: '#EBFCD8'
  surface-tint-mint: '#DDF9E6'
  accent-banner-from: '#D5F97E'
  accent-banner-to: '#E8FBE1'
  brand-accent-green: '#76D11B'
  text-primary: '#111410'
  text-secondary: '#6A7268'
  text-tertiary: '#9CA49A'
  border-subtle: '#EBF0E8'
  status-badge-bg: '#E9F8D6'
  status-badge-text: '#1E3A1A'
  rating-green: '#2F9E18'
typography:
  display-hero:
    fontFamily: Plus Jakarta Sans
    fontSize: 26px
    fontWeight: '800'
    lineHeight: 34px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 17px
    fontWeight: '700'
    lineHeight: 24px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 22px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-capsule:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.04em
  label-badge:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
  tabbar-label:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: '600'
    lineHeight: 14px
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  gutter: 0.75rem
  gutter-waterfall: 0.5rem
  margin: 1rem
  margin-detail: 1.25rem
  space-xxs: 0.125rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1rem
  space-xl: 1.25rem
  space-2xl: 1.5rem
---

## Brand & Style

The design system is crafted for a high-energy, contemporary mobile experience centered around pickleball culture, urban lifestyle sports, and active social discovery. Tailored for young, trend-conscious urban sports enthusiasts (ages 20–35), it balances athletic vitality with modern digital clarity. 

The aesthetic blends **Modern Tactile Minimalism** with **Neo-Sport High Energy**:
- **Electric Sport Core**: Built upon electric pickleball lime-green and deep racing spruce green, evoking speed, outdoor vitality, and fresh court aesthetics.
- **Cool-Tinted Airiness**: Pure white cards float over an ultra-light, subtle sage-tinted cold white canvas (`#F7F9F6`), keeping the interface breathable, daylight-crisp, and non-distracting.
- **Card-First Soft Geometry**: Generous rounded silhouettes (20px–24px on cards, full capsules on pills and indicators) deliver a friendly, tactile, and thumb-friendly mobile feel.
- **Focused Utility**: Rejecting aggressive ad patterns and unnecessary ornamentation, the interface prioritizes fast discovery, 44px+ interactive ergonomics, and frictionless content consumption.

## Colors

The palette draws directly from competitive court equipment, fluorescent ball dynamics, and lush outdoor turf:

- **Primary (`#8AE62C`) & Vivid Tertiary (`#76D11B`)**: Used for high-impact visual anchors, primary action buttons, active tab capsule indicator fills, and featured educational banners.
- **Secondary (`#1E3A1A`)**: Deep spruce green delivering uncompromising contrast for headline titles, heavy icons, and text overlay on primary green pills.
- **Surface & Canvas System**:
  - `surface-canvas` (`#F7F9F6`): A crisp, cool-white background with a calibrated microscopic green undertone that prevents sterile eye strain.
  - `surface-card` (`#FFFFFF`): Pristine white containers elevated against the canvas to delineate content blocks.
  - `surface-tint-green` (`#EBFCD8`): Soft functional tint for filter chips, tags, and active status counters.
- **Editorial Gradients**: Highlight banners feature soft two-point directional washes (e.g., `#D5F97E` down to `#E8FBE1`) to evoke sunlit court turf without degrading legibility.

## Typography

The type system pairs **Plus Jakarta Sans** for display, headings, and expressive body text with **Inter** for micro-data, telemetry overlays, and functional capsule tags. System fallback stacks (`-apple-system`, `BlinkMacSystemFont`, `PingFang SC`, `Noto Sans SC`) ensure crisp rendering across iOS and Android/WeChat runtimes.

- **Editorial Headers**: Bold, punchy weights (700–800) give titles immediate presence while preserving compact vertical rhythm.
- **Reading Comfort**: Long-form body sections maintain a minimum line-height of `1.6x` to maximize legibility.
- **Truncation Standards**: Feed cards strictly truncate at 2 lines; summaries, ratings, and selling tags cap at 1 single line with an ellipsis.
- **Legibility Guardrail**: Under no condition does text drop below 12px logical pixels for standard body descriptions, preserving mobile accessibility in outdoor daylight.

## Layout & Spacing

All spatial structures conform to a standard `375px × 812px` mobile baseline:

- **Horizontal Margins**: Standard feed views use an edge gutter of `16px` (`margin`). Detail views expand inward to `20px` (`margin-detail`) for single-column readability.
- **Waterfall Dual-Grid**: Double-column feeds (Venues, Gear showcase) employ a strict `8px` (`gutter-waterfall`) column separation.
- **Strict Ergonomic Touch Boundary**: Every standalone touch target (navigation controls, icon buttons, bookmark hearts, tab bar items) enforces a minimum hardware bounding box of **`44px × 44px`**, regardless of visible glyph dimensions.
- **Card Spacing Rhythm**: Standard card-to-card vertical gap is `12px` to `16px`, providing rhythm without creating excessive scroll detachment.

## Elevation & Depth

This system avoids murky, artificial drop shadows in favor of a crisp, daylight-reflective **Tonal Layering & Soft Ambient Aura**:

- **Card Resting Level**: Surface cards (`#FFFFFF`) float over `#F7F9F6` with a diffused ambient glow: `0px 6px 20px -4px rgba(22, 45, 18, 0.04)`.
- **Primary Hero Card Aura**: Featured banners and hero capsules utilize an energetic lime-tinted backglow: `0px 10px 28px -6px rgba(138, 230, 44, 0.28)`.
- **Top Navigation Bar**: Surface blurs (`backdrop-filter: blur(16px)`) with `rgba(247, 249, 246, 0.88)` fill to maintain separation during deep scrolls.
- **Bottom Navigation Dock**: Suspended sticky bar (`98rpx` base + dynamic safe-area-inset) framed with an ultra-thin upper hairline `rgba(0, 0, 0, 0.04)` and subtle soft-lift shadow (`0px -4px 16px rgba(0, 0, 0, 0.02)`).
- **Floating Overlays & Drawers**: Modals, bottom action bars, and SKU selection sheets utilize a dark tinted scrim (`rgba(17, 20, 16, 0.45)` with `backdrop-filter: blur(4px)`).

## Shapes

The shape architecture relies on friendly, organic curvature inspired by pickleball paddle contours and sports equipment:

- **Primary Cards & Containers**: Bound with an organic `20px` to `24px` radius (`rounded-xl` to custom `rounded-24`).
- **Pill & Capsule Badges**: Maximum full-radius curvature (`rounded-full`, 9999px) used for search bars, tag counters, video duration labels, difficulty pills, and active navigation indicators.
- **Embedded Media Aspect Ratios**:
  - News/Listing Thumbnails: `1:1` square (with `16px` corner radius).
  - Tutorial & Video Master: `16:9` widescreen.
  - Venue Showcase: `4:3` wide.
  - Equipment Product Shots: `1:1` square, centered on soft neutral or grey-lit backdrops.

## Components

### 1. Navigation & Tab Bar (Bottom Dock)
- **Architecture**: 5 persistent items: *首页 (Home)*, *资讯 (News)*, *教学 (Tutorials)*, *场地 (Venues)*, *装备 (Gear)*, *我的 (Profile)*.
- **Active State**: Inactive icons render with neutral grey outline (`#6A7268`). The active item sits within an electric lime-green capsule (`#8AE62C` or soft green pill) with dark spruce green glyph and typography (`#1E3A1A`).
- **Dimensions**: Base content height is `49px` (`98rpx`) plus bottom home indicator safe padding (`env(safe-area-inset-bottom)`).

### 2. Search Bar & Filter Header
- **Input Pill**: Height `44px`, background `#FFFFFF` with `rounded-full`, inner subtle border (`#EBF0E8`). Contains subtle search icon, placeholder text in `#9CA49A`, and right-anchored shortcut badge.
- **Quick Actions Bar**: Circular squircle icons (`44px × 44px`) on subtle colored pastel tints (blue, green, cyan, magenta, sage) accompanied by compact sub-labels.

### 3. Cards (Venue, Video & News)
- **Media Header**: Media has top `20px` rounded corners (or fully clipped within card). Badges (e.g., `⭐ 入门教学`, `02:45`, `室内·网红出片`) float with absolute positioning (`top: 12px`, `left: 12px` / `bottom: 12px`, `right: 12px`) as full-radius dark translucent pills.
- **Favorite Button**: Independent top-right circular button (`36px × 36px` circle with `44px` tap area) using white backdrop and soft hairline border; transitions to solid red/emerald active heart state on toggle.
- **Bottom Typography Cluster**: Clean 2-line title, location/coach tag with mini icon, and metadata indicators (e.g., views, rating `★ 4.9`).

### 4. Buttons & Badges
- **Primary CTA Button**: Height `48px`, `rounded-full`, background `#8AE62C`, active tap depression `transform: scale(0.97)` within 100ms. Text set in bold `#1E3A1A`.
- **Secondary / Ghost Button**: Height `44px`, border `1.5px solid #1E3A1A` or `#EBF0E8`, background transparent or `#FFFFFF`.
- **Micro Tags (Spec / Difficulty / Status)**: Height `24px`, horizontal padding `8px`, radius `9999px`. Tints matched contextually (e.g., `#EBFCD8` for active status, `#F0F2EE` for passive specifications).

### 5. Inputs & Form Fields
- **Text Inputs**: Height `48px`, background `#FFFFFF`, border `1px solid #E5EBE2`, radius `16px`. Active focus shifts border to `#76D11B` with a gentle green aura.