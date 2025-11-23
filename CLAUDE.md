# A* Pathfinding Simulator - AI Assistant Guide

## Project Overview

This is an interactive A* pathfinding simulator featuring a Gengar-themed board game. The project demonstrates the A* pathfinding algorithm with visual animation, allowing users to see how the algorithm explores the search space and finds optimal paths.

**Primary Language:** Python (backend) + HTML/JavaScript (frontend)
**Main Algorithm:** A* pathfinding with heuristic-based search
**UI Framework:** Vanilla JavaScript with Tailwind CSS

## Codebase Structure

```
a_star_simulator/
├── main.py          # Python backend server with A* implementation
├── index.html       # Frontend UI with game board and visualization
└── CLAUDE.md        # This file - AI assistant documentation
```

### File Responsibilities

#### `main.py` (296 lines)
- **Core A* Algorithm:** Implements A* pathfinding with diagonal movement support
- **HTTP Server:** Simple HTTP server serving pathfinding API endpoints
- **Game Logic:** Manages obstacles, fruits, and semi-barriers
- **Two Algorithm Variants:**
  - `astar()`: Standard implementation with console logging
  - `astar_visualize()`: Returns step-by-step visualization data

#### `index.html` (311 lines)
- **Game Board:** 6x6 grid visualization with SVG/image assets
- **Character Animation:** Smooth movement transitions for Gengar sprite
- **Trail Visualization:** Purple trail showing path history
- **API Integration:** Fetches pathfinding results from Python backend
- **Two Modes:**
  - "Iniciar": Execute final path only
  - "Visualizar Processo": Animate algorithm exploration process

## Key Components and Algorithms

### Node Class (main.py:8-24)
```python
class Node:
    indice: [row, col]           # Position coordinates
    pai: Node                     # Parent node for path reconstruction
    distancia_percorrida: float   # g(n) - cost from start
    h: float                      # h(n) - heuristic to goal
    fe: float                     # f(n) = g(n) + h(n)
    usos_fruta_restantes: int     # Remaining fruit uses for barrier crossing
```

**Important:** Nodes are uniquely identified by position AND remaining fruit uses, allowing different states at same position.

### Map Symbols
- `'C'`: Character start position (Gengar)
- `'S'`: Goal/destination (Saída)
- `'B'`: Barrier/obstacle (can be crossed with fruit)
- `'A'`: Fruit pickup (grants 1 use to cross barriers)
- `'F'`: Decorative fruit (no game effect)
- `''`: Empty walkable cell

### Movement System
- **8-directional movement:** Cardinal (cost: 1.0) + Diagonal (cost: 1.414)
- **Movement directions:** Defined in `direcoes_movimento` (main.py:26-29)

### Heuristic Function (main.py:66-69)
Uses Euclidean distance: `√((x2-x1)² + (y2-y1)²)`

### API Endpoints

#### `GET /get_path`
Returns final movement commands as JSON array:
```json
["direita", "baixo", "diagonal inferior direita", ...]
```

#### `GET /get_visualization_steps`
Returns detailed step-by-step algorithm execution:
```json
[
  {"type": "move", "coords": [0, 1]},
  {"type": "attempt", "from": [0, 1], "to": [1, 1], "direction": "baixo"},
  {"type": "blocked", "coords": [0, 2]},
  {"type": "add_open", "coords": [1, 1]}
]
```

## Development Workflows

### Running the Project

1. **Start Backend Server:**
   ```bash
   python3 main.py
   ```
   Server runs on `http://127.0.0.1:8000`

2. **Open Frontend:**
   Open `index.html` in a web browser (requires backend running)

3. **Interact:**
   - Click "Iniciar" to run pathfinding and animate result
   - Click "Visualizar Processo" to see A* exploration animation

### Testing Changes

When modifying the algorithm:
1. Test with `astar()` first (prints detailed console logs)
2. Verify path correctness
3. Update `astar_visualize()` if needed for visualization
4. Test frontend integration

### Modifying the Map

Edit `mapa` variable in `main.py:31-38` and `mapData` in `index.html:64-71`. **Both must match exactly.**

## Code Conventions

### Naming (Portuguese)
- **Variables/Functions:** Portuguese snake_case
  - `distancia_percorrida` (distance traveled)
  - `usos_fruta_restantes` (remaining fruit uses)
  - `obter_vizinhos()` (get neighbors)
  - `calcular_h()` (calculate heuristic)

- **Movement Directions:** Portuguese strings
  - "cima", "baixo", "esquerda", "direita"
  - "diagonal superior esquerda", etc.

### Code Style
- **Indentation:** 4 spaces (Python), 2 spaces (JavaScript)
- **Line Length:** Keep under 120 characters where reasonable
- **Comments:** Use Portuguese for inline comments
- **Function Names:** Descriptive, verb-based (e.g., `traduzir_caminho_para_comandos`)

### Python-Specific
- Use `heapq` for priority queue (open list)
- Use `set` for closed list (efficient membership testing)
- Maintain separate dictionary `dicionario_lista_aberta` for O(1) lookups

### JavaScript-Specific
- Use `const` for non-reassigned variables
- Arrow functions for callbacks
- Template literals for string interpolation
- `dataset` attributes for DOM data storage

## Important Implementation Details

### A* Algorithm Specifics

1. **Open List Management:**
   - Uses `heapq` (min-heap) for efficient extraction of lowest f-score node
   - Maintains parallel dictionary for O(1) membership testing
   - Re-pushes nodes when better path found (heap doesn't support update)

2. **Closed List:**
   - Implemented as `set` for O(1) membership testing
   - Nodes added after popping from open list
   - Prevents revisiting expanded nodes

3. **Path Reconstruction:**
   - Traverse parent pointers from goal to start
   - Reverse to get start-to-goal path
   - Convert to movement commands via `traduzir_caminho_para_comandos()`

4. **Fruit/Barrier Mechanics:**
   - Picking up fruit ('A') increments `usos_fruta_restantes`
   - Crossing barrier ('B') decrements counter (if > 0)
   - Barriers block movement when counter = 0
   - Creates different node states at same position

### Visualization System

**Frontend Animation Pipeline:**
1. Fetch visualization steps from `/get_visualization_steps`
2. Schedule animations using `setTimeout` with staggered delays
3. Animate character movement to each explored node
4. Show trail for committed path
5. Display visual feedback for attempts, blocks, skips

**Step Types:**
- `move`: Character moves to this node (committed to path)
- `attempt`: Character attempts move in direction (visual only)
- `blocked`: Movement blocked by obstacle/boundary
- `skipped_closed`: Node already in closed list
- `skipped_open`: Node already in open list with better cost
- `add_open`: Node added to open list

### Frontend Performance
- **Transition timing:** 0.3s for committed moves, 0.15s for attempts
- **Step delay:** 50ms between visualization steps
- **Movement delay:** 500ms between path steps
- **Image preloading:** Browser caches Pokémon sprites from URLs

## AI Assistant Guidelines

### When Modifying the Algorithm

1. **Always maintain synchronization** between `astar()` and `astar_visualize()`
2. **Test both functions** - visualization must match algorithm behavior
3. **Update both Python and JavaScript** if changing map structure
4. **Preserve Portuguese naming** - don't translate to English
5. **Keep console logging** in `astar()` for debugging

### When Modifying the UI

1. **Maintain 6x6 grid constraint** - hardcoded in multiple places
2. **Update both `mapData` and Python `mapa`** simultaneously
3. **Preserve sprite URLs** unless explicitly asked to change
4. **Keep z-index layering:** trails (15) < goal (15) < obstacles (10) < character (20)
5. **Test both buttons** - "Iniciar" and "Visualizar Processo"

### Common Tasks

#### Adding New Cell Types
1. Add symbol to `mapa` in Python
2. Add symbol to `mapData` in JavaScript
3. Update `obter_vizinhos()` logic if affects movement
4. Update `createBoard()` to render new type
5. Update this documentation

#### Changing Grid Size
1. Update `mapa` array dimensions (Python)
2. Update `mapData` array dimensions (JavaScript)
3. Update hardcoded `6` in loops to new size
4. Update grid classes: `grid-cols-{N} grid-rows-{N}`
5. Recalculate board pixel dimensions

#### Modifying Movement Costs
1. Update `obter_custo_passo()` function
2. Ensure diagonal cost > cardinal cost for optimal paths
3. Test with different map configurations
4. Consider impact on heuristic admissibility

#### Adding New Obstacles
1. Choose unused symbol (single character)
2. Add rendering logic in `createBoard()` (JavaScript)
3. Add movement restriction in `is_obstaculo()` (Python)
4. Add HTML rendering in `createBoard()` (JavaScript)
5. Update documentation symbols list

### Testing Checklist

- [ ] Python server starts without errors
- [ ] HTML loads in browser without console errors
- [ ] "Iniciar" button finds and animates path
- [ ] "Visualizar Processo" shows exploration animation
- [ ] Path avoids obstacles correctly
- [ ] Fruit pickup enables barrier crossing
- [ ] Character reaches goal (if path exists)
- [ ] Console logs show detailed algorithm execution
- [ ] Both `mapa` and `mapData` are synchronized

### Code Quality Standards

1. **No hardcoded magic numbers** - use named constants
2. **Validate inputs** - check map has 'C' and 'S' before running
3. **Handle errors gracefully** - return empty arrays on failure
4. **Maintain CORS headers** - required for local development
5. **Use semantic variable names** - avoid single letters except loop indices
6. **Comment complex logic** - especially A* specific optimizations
7. **Keep functions focused** - single responsibility principle

### Performance Considerations

- **Avoid excessive visualization steps** - can cause browser lag
- **Limit console logging** in production visualization
- **Use efficient data structures** (heapq, set, dict lookups)
- **Minimize DOM manipulation** - batch updates where possible
- **Cache DOM queries** - store element references

### Git Workflow

- **Branch naming:** Use `claude/` prefix for AI-assisted changes
- **Commit messages:** Describe what changed and why (Portuguese or English)
- **Push to remote:** Always use `git push -u origin <branch-name>`
- **Clean commits:** Each commit should be a logical unit of work

### Common Pitfalls to Avoid

1. **Desynchronized maps** - Always update both Python and JavaScript together
2. **Missing CORS headers** - Required for fetch() to work
3. **Incorrect z-index** - Character must be above trails, trails above cells
4. **Forgetting fruit state** - Node equality includes `usos_fruta_restantes`
5. **Off-by-one errors** - Grid is 0-indexed, validate bounds carefully
6. **Animation timing conflicts** - Ensure delays don't overlap incorrectly
7. **Heap update assumption** - Python heapq doesn't support decrease-key

### Debugging Tips

1. **Check console logs** - Both browser console and Python terminal
2. **Verify server running** - Look for "Iniciando servidor httpd na porta 8000..."
3. **Test API directly** - Visit `http://127.0.0.1:8000/get_path` in browser
4. **Inspect network tab** - Check fetch requests and responses
5. **Add breakpoints** - Use browser DevTools for JavaScript
6. **Add print statements** - Python logs are very detailed
7. **Check map symbols** - Ensure 'C' and 'S' exist in both maps

## Recent Changes (Git History)

- **0395897:** Refactored Node class to include `usos_fruta_restantes` for fruit/barrier mechanics
- **1e7811b:** Updated semi-barrier and fruit images
- **ba6f841:** Renamed variables/functions to Portuguese for consistency
- **9df2571:** Initial implementation of Gengar board game with A* pathfinding

## External Dependencies

### Python (Built-in)
- `copy`: Deep copy support (unused in current code)
- `math`: Mathematical functions (sqrt for Euclidean distance)
- `heapq`: Priority queue for open list
- `json`: JSON serialization for HTTP responses
- `http.server`: Simple HTTP server
- `time`: Time utilities (unused in current code)

### JavaScript (CDN)
- **Tailwind CSS:** `https://cdn.tailwindcss.com`
  - Used for: Utility-first styling, responsive grid, button styles

### Image Assets (External URLs)
- Gengar sprite: PokeAPI GitHub repository
- Obstacles: PNG Tree (lantern image)
- Fruits: Pinterest/PNG Tree (candle, fruit images)
- Goal: Art Poin (Hot Wheels car)

**Note:** Images loaded from external URLs may break if sources change. Consider downloading and serving locally for production.

## Future Enhancement Ideas

- Add configurable grid size in UI
- Support custom map editor
- Multiple characters/goals
- Different pathfinding algorithms (Dijkstra, BFS)
- Performance metrics (nodes explored, time taken)
- Save/load custom maps
- Mobile-responsive controls
- Sound effects for movement
- Different themes/skins

## Quick Reference

### Start Development
```bash
cd /home/user/a_star_simulator
python3 main.py
# Open index.html in browser
```

### Run Algorithm Standalone
```python
from main import astar, mapa
path = astar(mapa)
```

### Modify Map
```python
# main.py:31-38
mapa = [
    ['C','','','','B',''],
    ['','B','','','',''],
    # ... customize
]
```

### Check Current Branch
```bash
git branch --show-current
# Should be: claude/claude-md-mic768kw9w0gz33l-01EtCegVMExdDqii1RF92uAT
```

---

**Last Updated:** 2025-11-23
**Maintained by:** AI Assistant (Claude)
**Repository:** Danioclana/a_star_simulator
