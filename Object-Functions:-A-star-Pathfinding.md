* `a_star_search(weighted_directed_graph, src_node, dst_node, heuristic)` — A list of nodes which represents the 'best' path from src_node to dst_node.
* `cost_search(weighted_directed_graph, src_node, max_cost)` — A list of all possible points reachable from src_node within max_cost.
* `create_graph_from_level(level, (optional) tile_size_x, (optional) tile_size_y) -> directed graph` — Creates a directed graph based on the current level.
* `directed_graph(list_of_vertexes, adjacent_expression)` — a directed graph
* `plot_path(level, from_x, from_y, to_x, to_y, heuristic, (optional) weight_expr, (optional) tile_size_x, (optional) tile_size_y) -> list` — Returns a list of points to get from (from_x, from_y) to (to_x, to_y)
* `weighted_graph(directed_graph, weight_expression)` — a weighted directed graph
