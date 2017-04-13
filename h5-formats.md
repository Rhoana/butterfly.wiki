# HDF5 .json formats

## Example 1

```
{
  "dataset-path": "image",
  "filename": "\/n\/coxfs01\/data\/ECS_iarpa2016\/iarpa2016.h5"
}
```

## Example 2

```
[
  {
    "z-offset": 0,
    "dataset-path": "image",
    "filename": "\/n\/coxfs01\/data\/ECS_iarpa2016\/iarpa2016_00.h5"
  },
  ...
  {
    "z-offset": 133,
    "dataset-path": "image",
    "filename": "\/n\/coxfs01\/data\/ECS_iarpa2016\/iarpa2016_08.h5"
  }
]
```

## Example 3

```
[
  {
    "z-offset": 0,
    "y-offset": 0,
    "x-offset": 0,
    "filename": "\/n\/coxfs01\/data\/ECS_iarpa2016\/iarpa2016_00_00_00.h5"
  }
  ...
  {
    "z-offset": 123,
    "y-offset": 1908,
    "x-offset": 1233,
    "filename": "\/n\/coxfs01\/data\/ECS_iarpa2016\/iarpa2016_01_01_01.h5"
  }
]
```