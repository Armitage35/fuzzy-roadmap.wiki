# Roadmap object structure

> This document aims at figuring out how we want to structure our roadmap object in order to limit the amount of changes required later.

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
