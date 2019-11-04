Below is a general usage guide on the mixins/functions included in Pippip:

## @mixin bg-img($size)
- Helper mixin to bosh out css background images
- Accepts `$size` variable to control `background-size` property

Usage: `@include bg-img(cover);`

## @mixin li-reset
- Simple `<ul>`/`<ol>` reset mixin to remove default list styling

Usage: `@include li-reset;`

## @mixin ie($property, $value)
- Target IE9/10/11 only

Usage: `@include ie('display','block');`

## @include media()
- (include-media)[https://include-media.com/] sass plugin to allow easy inline media queries
- See link above for multiple examples

Usage: 
```sass
@include media('<sm') {
  display:none
}
```

## @function size($size, $base-font-size: $font-base-size, $unit: 'rem')
- Easily convert fixed size units (px) to relative ones (em/rem).
- Enables units to scale with root font size.

Usage: 
```sass
// Convert 20px to rem relative to root font size
.banner {
  margin-top: size(20px);
}

// Adding 'px' suffix is optional.
.banner {
  margin-top: size(20);
}

// Optionally specify the relative unit to convert to.
// Accepts either rem/em.
.banner {
  margin-top: size(20px, rem);
}

.banner {
  margin-top: size(20px, em);
}
```

## @mixin responsive-table($headers: ())
- Creates a responsive table
- Accepts a list of headers to replace main table headers on mobile.

Usage: 
```sass
table {
 @include responsive-table(
    $headers: (
      "Adult",
      "Student",
      "Jobseeker",
      "Under 26"
    )
  );
}
```