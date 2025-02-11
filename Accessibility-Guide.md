# Accessibility Guide

Ensuring accessibility in our UI components helps make our applications more inclusive and user-friendly. This guide covers how to use **Material-UI (MUI) components** in an accessibility-friendly manner.

---
This guide provides accessibility fixes for common MUI components.

### [`Select`](https://mui.com/material-ui/react-select/?srsltid=AfmBOooNGlTgs56J84rHVSvOvOEtekTKRIm-xaY-pk3w10rT6QCo6aFW) Component (Fixing Missing Form Label) 

#### ❌ Problem:
The `<Select>` component is missing a proper label, making it inaccessible for screen readers.

#### ✅ Solution:
Use an `InputLabel` with `htmlFor` and ensure the `Select` has `inputProps` with an `id`.

```tsx
<FormControl>
  <InputLabel htmlFor="bin-size-label">Bin Size</InputLabel>
  <Select label="Bin Size" inputProps={{ id: 'bin-size-label' }} value={value} onChange={handleChange}>
    <MenuItem value={5}>5</MenuItem>
    <MenuItem value={15}>15</MenuItem>
    <MenuItem value={60}>60</MenuItem>
  </Select>
</FormControl>
