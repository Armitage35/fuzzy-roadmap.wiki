# Object structure
> This document aims at figuring out our general object structure in order to limit the amount of changes required later.

```javascript
let roadmap = [
    {
        name: {
            displayName: string,
            fullName: string,
        },
        status: int,
        creationDate: date,
        order: number
        resolution: {
            resolved: boolean,
            resolutionDate: date
        },
        author: string
    }
]
```
