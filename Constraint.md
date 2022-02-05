# Constraint

```ts
/**
 * Type of options for {@link ConstraintNode}.
 */
type ConstraintNodeOptions<Events extends CanvasNodeEvents> = (CanvasNodeOptions<Events> & Partial<{
    /**
     * Whether the constraint is activated.
     * @default true
     */
    active: boolean;
    /**
     * One of the two bodies controlled by this constraint.
     * (The constraint only takes effect
     * when `(bodyA !== null) && (bodyB !== null)`.)
     * @default null
     */
    bodyA: BodyNode | null;
    /**
     * One of the two bodies controlled by this constraint.
     * (The constraint only takes effect
     * when `(bodyA !== null) && (bodyB !== null)`.)
     * @default null
     */
    bodyB: BodyNode | null;
    /**
     * Minimum length.
     * @default options.length
     */
    minLength: number;
    /**
     * Maximum length.
     * @default Math.max(options.minLength, options.length)
     */
    maxLength: number;
    /**
     * Default value of `minLength` and `maxLength`.
     * @default (bodyA && bodyB) ? Vector.distance(bodyA.offset, bodyB.offset) : 0
     */
    length: number;
    /**
     * The stiffness of the constraint.
     * @default 0.95
     */
    stiffness: number;
    /**
     * The stiffness of the constraint.
     * @default 0.1
     */
    elasticity: number;
    /**
     * The anchor position on `bodyA`. (relative to `bodyA`)
     * @default bodyA !=== null
     * ? (new Vector(bodyA.bounds.width / 2, bodyA.bounds.height / 2))
     * : new Vector()
     */
    anchorA: Vector;
    /**
     * The anchor position on `bodyB`. (relative to `bodyB`)
     * @default bodyA !=== null
     * ? (new Vector(bodyB.bounds.width / 2, bodyB.bounds.height / 2))
     * : new Vector()
     */
    anchorB: Vector;
}>);

/**
 * Class of constraint nodes.
 */
class ConstraintNode<Events extends CanvasNodeEvents = CanvasNodeEvents> extends CanvasNode<Events> {

    /**
     * Constructor of {@link ConstraintNode}.
     */
    constructor(options?: ConstraintNodeOptions<Events>);

    /**
     * @override CanvasNode.tag
     * @default 'constraint'
     */
    readonly tag: string;

    /**
     * Whether the constraint is activated.
     * @default true
     */
    active: boolean;

    /**
     * One of the two bodies controlled by this constraint.
     * (The constraint only takes effect
     * when `(bodyA !== null) && (bodyB !== null)`.)
     * @default null
     */
    bodyA: BodyNode | null;

    /**
     * One of the two bodies controlled by this constraint.
     * (The constraint only takes effect
     * when `(bodyA !== null) && (bodyB !== null)`.)
     * @default null
     */
    bodyB: BodyNode | null;

    /**
     * The stiffness of the constraint.
     * @default 0.95
     */
    stiffness: number;

    /**
     * The stiffness of the constraint.
     * @default 0.1
     */
    elasticity: number;

    /**
     * Minimum length.
     * @default options.length
     */
    minLength: number;

    /**
     * Maximum length.
     * @default Math.max(options.minLength, options.length)
     */
    maxLength: number;

    /**
     * The anchor position on `bodyA`. (relative to `bodyA`)
     * @default bodyA !=== null
     * ? (new Vector(bodyA.bounds.width / 2, bodyA.bounds.height / 2))
     * : new Vector()
     */
    anchorA: Vector;

    /**
     * The anchor position on `bodyB`. (relative to `bodyB`)
     * @default bodyA !=== null
     * ? (new Vector(bodyB.bounds.width / 2, bodyB.bounds.height / 2))
     * : new Vector()
     */
    anchorB: Vector;

    /**
     * @override CanvasNode.updateLayout
     */
    protected updateLayout(timeStamp: number): void;

    /**
     * @override CanvasNode.renderSelf
     */
    protected renderSelf(renderer: Renderer): void;
}
```
