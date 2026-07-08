# GECS

> **Entity Component System for Godot 4.x**

Build scalable, maintainable games with clean separation of data and logic. GECS integrates seamlessly with Godot's node system while providing powerful query-based entity filtering.

> [!NOTE]
> **This is a vendored fork of [csprance/gecs](https://github.com/csprance/gecs).**
> It exists to carry patches needed for headless / CI test execution that have
> not landed upstream — notably a **headless parse-order deadlock** fix tracked
> on the [`fix/headless-parse-deadlock`](../../tree/fix/headless-parse-deadlock)
> branch. The install options below deliver **this fork**, not the upstream
> Asset Library release. Upstream GECS is otherwise the source of truth for
> features and examples; see [Divergence from upstream](#divergence-from-upstream).

## Key Features

- 🎯 **Godot Integration** - Works with nodes, scenes, and editor
- 🚀 **High Performance** - Optimized queries with automatic caching
- 🔧 **Flexible Queries** - Find entities by components, relationships, or properties
- 🔍 **Debug Viewer** - Real-time inspection and performance monitoring
- 📦 **Editor Support** - Visual component editing and scene integration
- 🎮 **Battle Tested** - Used in games being actively developed
- 🌐 **Multiplayer** - GECS goes Multiplayer! Check out the [GECS Network Module](addons/gecs/network/README.md)

## Requirements

Godot 4.x (tested with 4.6+)

## Installation

> Install **this fork** to pick up the vendored patches. The Godot Asset Library
> entry and the `csprance/gecs` submodule deliver upstream GECS, which does not
> include them.

### Option A: Manual Copy

Download a release zip from this repo's [Releases](../../releases), copy `addons/gecs/` into your project, then enable the plugin in **Project Settings > Plugins**.

### Option B: Git Submodule

```bash
git submodule add https://github.com/ChrisTutorials/gecs-vendored.git addons/gecs
```

Then enable the plugin in **Project Settings > Plugins**.

### Option C: Upstream Asset Library (no fork patches)

If you do not need the vendored patches, you can install upstream GECS from the
Godot editor AssetLib tab (search **"GECS"**) or `git submodule add -b release-v6.8.1 https://github.com/csprance/gecs.git addons/gecs`. That path does **not** include this fork's changes.

## Quick Start

```gdscript
# All component properties need a default value or Godot will error on export

# Pattern 1: @export var with default (no constructor needed)
class_name C_Health extends Component
@export var max_health: int = 100
@export var current_health: int = 100

# Pattern 2: _init() with parameter AND a default on the property
class_name C_Velocity extends Component
@export var direction: Vector3 = Vector3.ZERO
func _init(v: Vector3 = Vector3.ZERO) -> void:
    direction = v

# Create entities and add components
var player = Entity.new()
player.add_component(C_Health.new())
player.add_component(C_Velocity.new(Vector3(5, 0, 0)))

var target = Entity.new()
target.add_component(C_Health.new())
target.add_component(C_Velocity.new(Vector3(-5, 0, 0)))

# Add entities to the world
ECS.world.add_entity(player)
ECS.world.add_entity(target)

# Add relationships between entities
player.add_relationship(Relationship.new(C_AllyTo.new(), target))

# Systems define which entities to process
class_name VelocitySystem extends System

func query() -> QueryBuilder:
    return q.with_all([C_Velocity])

func process(entities: Array[Entity], components: Array, delta: float) -> void:
    for entity in entities:
        var vel := entity.get_component(C_Velocity) as C_Velocity
        entity.position += vel.direction * delta

# Register the system and start processing
ECS.world.add_system(VelocitySystem.new())

func _process(delta: float) -> void:
    ECS.process(delta)
```

## Quick Start Steps

1. **Install**: Download to `addons/gecs/` and enable in Project Settings
2. **Follow Guide**: [Get your first ECS project running in 5 minutes →](addons/gecs/docs/GETTING_STARTED.md)
3. **Learn More**: [Understand core ECS concepts →](addons/gecs/docs/CORE_CONCEPTS.md)

## Complete Documentation

**All documentation is located in the addon folder:**

**→ [Complete Documentation Index](addons/gecs/README.md)**

### Quick Navigation

- **[Getting Started](addons/gecs/docs/GETTING_STARTED.md)** - Build your first ECS project (5 min)
- **[Core Concepts](addons/gecs/docs/CORE_CONCEPTS.md)** - Understand Entities, Components, Systems, Relationships (20 min)
- **[Best Practices](addons/gecs/docs/BEST_PRACTICES.md)** - Write maintainable ECS code (15 min)
- **[Troubleshooting](addons/gecs/docs/TROUBLESHOOTING.md)** - Solve common issues quickly

### Advanced Features

- **[Component Queries](addons/gecs/docs/COMPONENT_QUERIES.md)** - Advanced property-based filtering
- **[Relationships](addons/gecs/docs/RELATIONSHIPS.md)** - Entity linking and associations
- **[Observers](addons/gecs/docs/OBSERVERS.md)** - Reactive systems for component changes
- **[Performance Optimization](addons/gecs/docs/PERFORMANCE_OPTIMIZATION.md)** - Make your games run fast

## Example Games

- **[GECS-101](https://github.com/csprance/gecs-101)** - A simple example
- **[Zombies Ate My Neighbors](https://github.com/csprance/gecs/tree/zombies-ate-my-neighbors/game)** - Action arcade game
- **[Breakout Clone](https://github.com/csprance/gecs/tree/breakout/game)** - Classic brick breaker

## Community

- **Discord**: [Join our community](https://discord.gg/eB43XU2tmn)
- **Issues**: [Report bugs or request features](https://github.com/ChrisTutorials/gecs-vendored/issues)
- **Discussions**: [Ask questions and share projects](https://github.com/csprance/gecs/discussions)

## Divergence from upstream

This fork tracks upstream [csprance/gecs](https://github.com/csprance/gecs)
closely for features, API, and examples. It additionally carries:

- **Headless parse-order deadlock fix** — on the
  [`fix/headless-parse-deadlock`](../../tree/fix/headless-parse-deadlock)
  branch, needed for headless `godot --headless` scans and CI test runs.
- **Example/debugger theming** — minor debugger light-theme and example tweaks.

Sync policy: rebase upstream commits onto this fork; keep fork-specific patches
on their own branches (not squashed into the upstream-tracking history) so they
remain easy to re-apply as upstream moves.

## License

MIT - See [LICENSE](LICENSE) for details.

---

_GECS is provided as-is. If it breaks, you get to keep both pieces._

[![Star History Chart](https://api.star-history.com/svg?repos=csprance/gecs&type=Date)](https://star-history.com/#csprance/gecs&Date)
