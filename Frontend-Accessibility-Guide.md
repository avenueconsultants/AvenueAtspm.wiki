# Accessibility Guide
Ensuring accessibility in our UI components helps make our applications more inclusive and user-friendly. This guide covers how to use **Material-UI (MUI) components** in an accessibility-friendly manner.
---
This guide provides accessibility fixes for common MUI components.

### Missing Form Label
#### [`Select`](https://mui.com/material-ui/react-select/?srsltid=AfmBOooNGlTgs56J84rHVSvOvOEtekTKRIm-xaY-pk3w10rT6QCo6aFW)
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
```

### Broken ARIA Labels in Dialog Components
#### [`Dialog`](https://mui.com/material-ui/react-dialog/?srsltid=AfmBOoofkyNIadF5HpSW6AqJl7Kg2zXbEau1fRNCLlNTP_TD7DBkBRU6)
Add a aria-labelledby to the Dialog Componet. Below that add a DialogTitle Component. If you don't want the DialogTitle to be physically displayed add sx={{ display: 'none' }}

```tsx
<Dialog
  open={open}
  onClose={onClose}
  aria-labelledby="route-popup-title"
>
  <DialogTitle sx={{ display: 'none' }} id="route-popup-title">
    Route Popup
  </DialogTitle>
</Dialog>

```