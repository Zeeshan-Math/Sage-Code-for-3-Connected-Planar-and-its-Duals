# Sage-Code-for-3-Connected-Planar-and-its-Duals

# Firstly, here is a code for the zero forcing number that we firstly save in our sage environment. Please go to edit mode or copy all lines.

def is_zero_forcing_set(G, Z):
    """
    Check whether Z is a zero forcing set of graph G.

    Parameters:
        G : Sage graph
        Z : set/list of vertices

    Returns:
        True if Z is a zero forcing set, otherwise False.
    """

    # Initially, vertices in Z are black
    black = set(Z)

    # Apply the color-change rule repeatedly
    changed = True

    while changed:
        changed = False

        # Find all possible forces
        forces = []

        for u in black:
            blue_neighbors = [v for v in G.neighbors(u) if v not in black]

            # u has exactly one blue neighbor
            if len(blue_neighbors) == 1:
                v = blue_neighbors[0]
                forces.append(v)

        # Perform the forces
        for v in forces:
            if v not in black:
                black.add(v)
                changed = True

    # All vertices must become black
    return len(black) == G.num_verts()


def zero_forcing_number(G):
    """
    Compute the zero forcing number Z(G).
    """

    V = list(G.vertices())
    n = len(V)

    # Try subsets in increasing order
    for k in range(1, n + 1):

        for Z in Subsets(V, k):

            if is_zero_forcing_set(G, Z):
                return k

# After saving zero forcing code, 3-connected planar and its dual code is ready for work in Sage. 


import os
import csv
import uuid
from datetime import datetime
from collections import Counter


#============================================================
#1. PARAMETERS AND OUTPUT DIRECTORY
#============================================================

n = write order here

preferred_root = (
    f"/mnt/c/Users/mzesh/Downloads/order{n}_graphs"
)

#Create a unique directory for every execution
run_id = datetime.now().strftime("%Y%m%d_%H%M%S")
run_id += "_" + uuid.uuid4().hex[:6]

try:

    os.makedirs(preferred_root, exist_ok=True)

    # Test write permission
    test_file = os.path.join(
        preferred_root,
        f"permission_test_{run_id}.tmp"
    )

    with open(test_file, "w") as f:
        f.write("Permission test")

    os.remove(test_file)

    root = os.path.join(
        preferred_root,
        f"run_{run_id}"
    )

    os.makedirs(root)

    print("Using Windows Downloads directory.")

except OSError as e:

    print("Windows directory unavailable.")
    print("Switching to Linux home directory.")
    print("Reason:", e)

    root = os.path.expanduser(
        f"~/order{n}_graphs/run_{run_id}"
    )

    os.makedirs(root, exist_ok=True)


#Create graph folders

original_folder = os.path.join(
    root, "original_graphs"
)

dual_folder = os.path.join(
    root, "dual_graphs"
)

os.makedirs(original_folder, exist_ok=True)
os.makedirs(dual_folder, exist_ok=True)


#Output CSV files

summary_file = os.path.join(
    root,
    f"zero_forcing_numbers_order{n}.csv"
)

distribution_file = os.path.join(
    root,
    f"zero_forcing_distribution_order{n}.csv"
)

extremes_file = os.path.join(
    root,
    f"zero_forcing_extremes_order{n}.csv"
)

print("\nOutput directory:", root)


#============================================================
#2. GENERATE 3-CONNECTED PLANAR GRAPHS
#============================================================

def is_3_connected_planar(G):

    return (
        G.is_connected()
        and G.vertex_connectivity() >= 3
        and G.is_planar()
    )


print("\nGenerating 3-connected planar graphs...")

graphs_3cp = [
    G for G in graphs.nauty_geng(str(n))
    if is_3_connected_planar(G)
]

#Consistent graph ordering
graphs_3cp.sort(
    key=lambda G: G.graph6_string()
)

total_graphs = len(graphs_3cp)

print("=" * 65)
print("GRAPH GENERATION COMPLETED")
print("=" * 65)

print("Order:", n)
print("Total 3-connected planar graphs:", total_graphs)

print("=" * 65)


#============================================================
#3. STORAGE FOR COMPUTATIONAL RESULTS
#============================================================

original_Z = []
dual_Z = []

original_ids = {}
dual_ids = {}

#Store graph6 representations of extremal graphs
original_graph6 = {}
dual_graph6 = {}


#============================================================
#4. COMPUTE ZERO FORCING NUMBERS AND SAVE GRAPHS
#============================================================

print("\nStarting zero forcing computations...\n")


with open(
    summary_file,
    "w",
    newline="",
    encoding="utf-8"
) as csvfile:

    writer = csv.writer(csvfile)

    writer.writerow([

        "Graph_ID",

        "Original_Order",
        "Original_Size",
        "Original_Zero_Forcing_Number",

        "Dual_Order",
        "Dual_Size",
        "Dual_Zero_Forcing_Number",

        "Original_Graph6",
        "Dual_Graph6"

    ])

    for i, G in enumerate(graphs_3cp, 1):

        graph_id = f"G{n}_{i:04d}"

        #----------------------------------------------------
        #ORIGINAL GRAPH
        #----------------------------------------------------

        Z_G = int(zero_forcing_number(G))

        #----------------------------------------------------
        #PLANAR DUAL
        #----------------------------------------------------

        G.is_planar(set_embedding=True)

        D = G.planar_dual()

        Z_D = int(zero_forcing_number(D))

        #----------------------------------------------------
        #STORE ZERO FORCING NUMBERS
        #----------------------------------------------------

        original_Z.append(Z_G)
        dual_Z.append(Z_D)

        original_ids.setdefault(
            Z_G, []
        ).append(graph_id)

        dual_ids.setdefault(
            Z_D, []
        ).append(graph_id)

        # Store graph6 strings
        original_graph6[graph_id] = (
            G.graph6_string()
        )

        dual_graph6[graph_id] = (
            D.graph6_string()
        )

        #----------------------------------------------------
        #DISPLAY PROGRESS
        #----------------------------------------------------

        print(
            f"{graph_id}: "
            f"Z(G) = {Z_G}, "
            f"Z(G*) = {Z_D}"
        )

        #----------------------------------------------------
        #SAVE ORIGINAL AND DUAL GRAPHS
        #----------------------------------------------------

        graph_data = [

            (
                G,
                original_folder,
                graph_id + "_original",
                f"{graph_id}: Z(G) = {Z_G}"
            ),

            (
                D,
                dual_folder,
                graph_id + "_dual",
                f"{graph_id}: Z(G*) = {Z_D}"
            )

        ]

        for graph, folder, filename, title in graph_data:

            # Save graph6 file
            g6_file = os.path.join(
                folder,
                filename + ".g6"
            )

            with open(
                g6_file,
                "w",
                encoding="ascii"
            ) as graph_file:

                graph_file.write(
                    graph.graph6_string() + "\n"
                )

            # Save PNG visualization
            png_file = os.path.join(
                folder,
                filename + ".png"
            )

            graph.plot(
                layout="planar",
                vertex_labels=True,
                title=title
            ).save(png_file)

        #----------------------------------------------------
        #WRITE INDIVIDUAL RESULTS
        #----------------------------------------------------

        writer.writerow([

            graph_id,

            int(G.order()),
            int(G.size()),
            Z_G,

            int(D.order()),
            int(D.size()),
            Z_D,

            G.graph6_string(),
            D.graph6_string()

        ])

        # Preserve completed rows in case of interruption
        csvfile.flush()


#============================================================
#5. ZERO FORCING FREQUENCY AND EXTREME ANALYSIS
#============================================================

def analyze_zero_forcing(
    values,
    graph_ids,
    graph_type
):

    if not values:

        print(
            f"No results available for {graph_type}."
        )

        return None

    # Frequency distribution
    frequency = Counter(values)

    # Minimum and maximum
    minimum = int(min(values))
    maximum = int(max(values))

    # Number of graphs attaining the extremes
    min_count = int(frequency[minimum])
    max_count = int(frequency[maximum])

    print("\n")
    print("=" * 65)
    print(f"{graph_type} ZERO FORCING DISTRIBUTION")
    print("=" * 65)

    print("Total graphs:", len(values))

    #--------------------------------------------------------
    #FREQUENCY DISTRIBUTION
    #--------------------------------------------------------

    print("\nFREQUENCY DISTRIBUTION")
    print("-" * 65)

    print(
        f"{'Zero Forcing Number':<25}"
        f"{'Number of Graphs':<20}"
        f"{'Percentage':<15}"
    )

    print("-" * 65)

    for z in range(minimum, maximum + 1):

        count = int(frequency.get(z, 0))

        percentage = float(
            100 * count / len(values)
        )

        print(
            f"{z:<25}"
            f"{count:<20}"
            f"{percentage:.2f}%"
        )

    print("-" * 65)

    #--------------------------------------------------------
    #MINIMUM ZERO FORCING NUMBER
    #--------------------------------------------------------

    print("\nMINIMUM ZERO FORCING NUMBER")

    print("Minimum Z(G):", minimum)

    print(
        "Number of graphs attaining minimum:",
        min_count
    )

    print(
        "Graph IDs attaining minimum:",
        graph_ids[minimum]
    )

    #--------------------------------------------------------
    #MAXIMUM ZERO FORCING NUMBER
    #--------------------------------------------------------

    print("\nMAXIMUM ZERO FORCING NUMBER")

    print("Maximum Z(G):", maximum)

    print(
        "Number of graphs attaining maximum:",
        max_count
    )

    print(
        "Graph IDs attaining maximum:",
        graph_ids[maximum]
    )

    print("=" * 65)

    return {

        "frequency": frequency,

        "minimum": minimum,
        "maximum": maximum,

        "min_count": min_count,
        "max_count": max_count,

        "min_ids": graph_ids[minimum],
        "max_ids": graph_ids[maximum]

    }


 ============================================================
#6. ANALYZE ORIGINAL AND DUAL GRAPHS
#============================================================

original_results = analyze_zero_forcing(
    original_Z,
    original_ids,
    "ORIGINAL GRAPHS"
)

dual_results = analyze_zero_forcing(
    dual_Z,
    dual_ids,
    "PLANAR DUAL GRAPHS"
)


#============================================================
#7. SAVE FREQUENCY DISTRIBUTION
#============================================================

with open(
    distribution_file,
    "w",
    newline="",
    encoding="utf-8"
) as csvfile:

    writer = csv.writer(csvfile)

    writer.writerow([

        "Graph_Type",
        "Zero_Forcing_Number",
        "Number_of_Graphs",
        "Percentage",
        "Is_Minimum",
        "Is_Maximum"

    ])

    datasets = [

        ("Original", original_Z, original_results),

        ("Dual", dual_Z, dual_results)

    ]

    for graph_type, values, results in datasets:

        if results is None:
            continue

        for z in range(
            results["minimum"],
            results["maximum"] + 1
        ):

            count = int(
                results["frequency"].get(z, 0)
            )

            percentage = float(
                100 * count / len(values)
            )

            writer.writerow([

                graph_type,
                z,
                count,
                round(percentage, 4),

                z == results["minimum"],
                z == results["maximum"]

            ])


#============================================================
#8. SAVE EXTREMAL GRAPH INFORMATION
#============================================================

with open(
    extremes_file,
    "w",
    newline="",
    encoding="utf-8"
) as csvfile:

    writer = csv.writer(csvfile)

    writer.writerow([

        "Graph_Type",
        "Graph_ID",
        "Zero_Forcing_Number",
        "Extreme_Type",
        "Graph6"

    ])

    datasets = [

        (
            "Original",
            original_results,
            original_ids,
            original_graph6
        ),

        (
            "Dual",
            dual_results,
            dual_ids,
            dual_graph6
        )

    ]

    for graph_type, results, graph_ids, graph6_data in datasets:

        if results is None:
            continue

        # Minimum extremal graphs
        for graph_id in results["min_ids"]:

            writer.writerow([

                graph_type,
                graph_id,
                results["minimum"],
                "Minimum",
                graph6_data[graph_id]

            ])

        # Maximum extremal graphs
        for graph_id in results["max_ids"]:

            writer.writerow([

                graph_type,
                graph_id,
                results["maximum"],
                "Maximum",
                graph6_data[graph_id]

            ])


#============================================================
#9. FINAL COMPUTATIONAL SUMMARY
#============================================================

print("\n")
print("=" * 65)
print("COMPUTATION COMPLETED SUCCESSFULLY")
print("=" * 65)

print("Graph order:", n)

print(
    "Total non-isomorphic 3-connected planar graphs:",
    total_graphs
)

if original_results is not None:

    print("\nORIGINAL GRAPHS")

    print(
        "Minimum Z(G):",
        original_results["minimum"]
    )

    print(
        "Maximum Z(G):",
        original_results["maximum"]
    )

    print(
        "Graphs attaining minimum:",
        original_results["min_count"]
    )

    print(
        "Graphs attaining maximum:",
        original_results["max_count"]
    )


if dual_results is not None:

    print("\nDUAL GRAPHS")

    print(
        "Minimum Z(G*):",
        dual_results["minimum"]
    )

    print(
        "Maximum Z(G*):",
        dual_results["maximum"]
    )

    print(
        "Graphs attaining minimum:",
        dual_results["min_count"]
    )

    print(
        "Graphs attaining maximum:",
        dual_results["max_count"]
    )


print("\nOUTPUT FILES")
print("-" * 65)

print("Original graphs:", original_folder)
print("Dual graphs:", dual_folder)

print("Individual data:", summary_file)

print("Frequency distribution:", distribution_file)

print("Extremal graphs:", extremes_file)

print("=" * 65)


    return n
