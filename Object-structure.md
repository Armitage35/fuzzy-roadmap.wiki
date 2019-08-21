# Object structure
> This document aims at figuring out our general object structure in order to limit the amount of changes required later.

```javascript
let roadmap = [
    {
        name: string,
        status: int,
        creationDate: date,
        resolution: {
            resolved: boolean,
            resolutionDate: date
        },
        author: string
    }
]
```
