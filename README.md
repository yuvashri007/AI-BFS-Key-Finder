# AI-BFS-Key-Finder
Python implementation of Breadth First Search (BFS) to find keys in a room using an AI agent.


from collections import deque

def ai_bfs_find_keys1(room, start, goal_item):
    rows, cols = len(room), len(room[0])

    # AI Queue stores: (current_tile, path_taken_so_far, distance_layer)
    queue = deque([(start, [start], 0)])
    visited = {start}

    # AI Movement Rules: Up, Down, Left, Right
    directions = [("Up", -1, 0), ("Down", 1, 0), ("Left", 0, -1), ("Right", 0, 1)]

    print(f"AI Agent starting at {start} searching for '{goal_item}'...\n")

    step = 0
    while queue:
        (r, c), path, dist = queue.popleft()
        print(f"--- Step {step} ---")
        print(f"Current Room Tile: {(r, c)}")
        print(f"Path taken so far: {path}")
        print(f"Distance: {dist}")
        print(f"Queue State: {list(queue)}")

        # Goal Test
        if room[r][c] == goal_item:
            print(f"\n--> FOUND '{goal_item}' at {(r, c)}!")
            return path

        # Expand directions
        for move_name, dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                if room[nr][nc] == "SOFA":
                    print(f"  * Blocked by SOFA at {(nr, nc)}")
                elif (nr, nc) not in visited:

                    visited.add((nr, nc))
                    queue.append(((nr, nc), path + [(nr, nc)], dist + 1))
                    print(f"  * Added to Queue: {(nr, nc)}")
        print()
        step += 1

    return None

# --- Exact 3x3 Room Setup ---
room_grid = [
    ["YOU", ".", "."],
    [".", "SOFA", "."],
    [".", ".", "KEYS"],
]

start_tile = (0, 0)
shortest_path = ai_bfs_find_keys1(room_grid, start_tile, "KEYS")

