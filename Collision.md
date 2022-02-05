# Collision

```ts
/**
 * Type of collision checking results.
 */
interface CollisionResult {
    readonly overlap: number;
    /**
     * Points to bodyB from bodyA.
     */
    readonly overlapVector: Vector;
}

/**
 * Type of collision information.
 */
interface CollisionInfo extends CollisionResult {
    readonly bodyA: BodyNode;
    readonly bodyB: BodyNode;
    readonly edgeVector: Vector | null;
    /**
     * bodyB.velocity - bodyA.velocity
     */
    readonly relativeVelocity: Vector;
}

/**
 * Type of collision checkers.
 * (Returns a {@link CollisionResult} object
 * if the given two objects collide with each other;
 * returns `null` otherwise.)
 */
type CollisionChecker = (bodyA: BodyNode, bodyB: BodyNode) => CollisionResult | null;

/**
 * Collision-related APIs.
 */
namespace Collision {

    /**
     * Find collisions among the given bodies.
     */
    const find: (bodies: BodyNode[], checker: CollisionChecker) => CollisionInfo[];

    /**
     * Handle the given collisions.
     */
    const handle: (collisions: CollisionInfo[], timeStamp?: number | undefined) => void;

    /**
     * Equal to `Collision.handle(Collision.find(bodies, checker))`.
     */
    const findAndHandle: (bodies: BodyNode[], checker: CollisionChecker, timeStamp?: number | undefined) => void;

    /**
     * Built-in checkers.
     */
    namespace Checkers {

        /**
         * AABB collision checker.
         * (Uses box models; checks bounds only)
         */
        const AABB: CollisionChecker;

        /**
         * Separate Axis Testing.
         * (Uses polygon vertices to check collisions.)
         */
        const SAT: CollisionChecker;
    }
}
```
