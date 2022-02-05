# Utils

```ts
/**
 * Utility APIs.
 */
namespace Utils {

    /**
     * Create an anchor body at specific position.
     * (Equal to: `new BodyNode({ offsetX, offsetY, active: false })`.)
     */
    const createAnchor: <Events extends BodyNodeEvents = BodyNodeEvents>(offsetX: number, offsetY: number) => BodyNode<Events>;
}
```
