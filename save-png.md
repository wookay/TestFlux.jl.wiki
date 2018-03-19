```julia-repl
julia> img = FashionMNIST.convert2image(test_x[:,:,1])

julia> using FileIO

julia> save("boots.png", img)
```

```html
<style type="text/css">
.pixelated {
  -ms-interpolation-mode: nearest-neighbor; // IE 7+ (non-standard property)
  image-rendering: -webkit-optimize-contrast; // Safari 6, UC Browser 9.9
  image-rendering: -webkit-crisp-edges; // Safari 7+
  image-rendering: -moz-crisp-edges; // Firefox 3.6+
  image-rendering: -o-crisp-edges; // Opera 12
  image-rendering: pixelated; // Chrome 41+ and Opera 26+
  width: 28px;
  height: 28px;
}
</style>
<div>
  <img src="boots.png" class="pixelated">
</div>
```