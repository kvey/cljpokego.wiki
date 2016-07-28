Comparsion of cell traversal algorithms
----




### Next Neighbor Traversal
Used by:
*  https://github.com/AHAAAAAAA/PokemonGo-Map
*  https://github.com/Daplie/Pokemon-GO-node-api
*  https://github.com/modrzew/pokeminer 
*  https://github.com/TheZ3ro/pkmngo-map/blob/maps/main.py
*  https://github.com/TBTerra/spawnScan
*  https://github.com/Mila432/Pokemon_Go_API/

```python
def getNeighbors():
    origin = CellId.from_lat_lng(LatLng.from_degrees(FLOAT_LAT, FLOAT_LONG)).parent(15)
    walk = [origin.id()]
    # 10 before and 10 after
    next = origin.next()
    prev = origin.prev()
    for i in range(10):
        walk.append(prev.id())
        walk.append(next.id())
        next = next.next()
        prev = prev.prev()
    return walk

```

Visualization:

![next neighbor traversal](images/cellfwdback2ex.png)


### Cell Lookup
Used by:
*  https://github.com/emeth-/pokelocater

```python
def getNeighbors():
    origin = CellId.from_lat_lng(LatLng.from_degrees(FLOAT_LAT, FLOAT_LONG)).parent(15)
 
    walk = [origin.id()]
  
    #get the 8 neighboring cells
    path = [90,180,270,270,0,0,90,90]

    origin_lat = FLOAT_LAT
    origin_lng = FLOAT_LONG
  
    R = 6379.1 #earth
    for direction in path:
        bearing = math.radians(direction)
        #choose a distance based on direction to get us into the adjoining cell
        if direction in [0, 180]:
            distance = 0.305 #approx distance in km from centroid of cell to next NS cell centroid
        elif direction in [90,270]:
            distance = 0.213 #approx distance in km from centroid of cell to next EW cell centroid

        lat1 = math.radians(origin_lat)
        lng1 = math.radians(origin_lng)

        lat2 = math.asin( math.sin(lat1)*math.cos(distance/R) +
          math.cos(lat1)*math.sin(distance/R)*math.cos(bearing))
        lng2 = lng1 + math.atan2(math.sin(bearing)*math.sin(distance/R)*math.cos(lat1),
          math.cos(distance/R)-math.sin(lat1)*math.sin(lat2))
      
        lat2 = math.degrees(lat2)
        lng2 = math.degrees(lng2)

        new_cell = CellId.from_lat_lng(LatLng.from_degrees(lat2, lng2)).parent(15)
        walk.append(new_cell.id())

        origin_lat = lat2
        origin_lng = lng2
  
    #be sure that whatever walk length is here that you set the length of f2 in the request to be the same
    return walk
```

No Visualization 


### Edge Traversal
Used by:
*  https://github.com/AeonLucid/POGOLib


This implementation does not do additional traversal from a request to their system, 
player position is per session and changed
```csharp
namespace POGOLib.Util
{
    internal static class MapUtil
    {
        public static ulong[] GetCellIdsForLatLong(double latitude, double longitude)
        {
            var latLong = S2LatLng.FromDegrees(latitude, longitude);
            var cell = S2CellId.FromLatLng(latLong);
            var cellId = cell.ParentForLevel(15);
            var cells = cellId.GetEdgeNeighbors();
            var cellIds = new List<ulong>
            {
                cellId.Id
            };

            foreach (var cellEdge1 in cells)
            {
                if (!cellIds.Contains(cellEdge1.Id)) cellIds.Add(cellEdge1.Id);

                foreach (var cellEdge2 in cellEdge1.GetEdgeNeighbors())
                {
                    if (!cellIds.Contains(cellEdge2.Id)) cellIds.Add(cellEdge2.Id);
                }
            }

            return cellIds.ToArray();
        }
    }
}
```

Visualization: 

![Edge Traversal](images/celledges.png)

### FaceIJ Expansion
Used by: 
*  https://github.com/Grover-c13/PokeGOAPI-Java

```java
	public List<Long> getCellIds(double latitude, double longitude, int width) {
		S2LatLng latLng = S2LatLng.fromDegrees(latitude, longitude);
		S2CellId cellId = S2CellId.fromLatLng(latLng).parent(15);

		MutableInteger index = new MutableInteger(0);
		MutableInteger jindex = new MutableInteger(0);


		int level = cellId.level();
		int size = 1 << (S2CellId.MAX_LEVEL - level);
		int face = cellId.toFaceIJOrientation(index, jindex, null);

		List<Long> cells = new ArrayList<Long>();

		int halfWidth = (int) Math.floor(width / 2);
		for (int x = -halfWidth; x <= halfWidth; x++) {
			for (int y = -halfWidth; y <= halfWidth; y++) {
				cells.add(S2CellId.fromFaceIJ(face, index.intValue() + x * size, jindex.intValue() + y * size).parent(15).id());
			}
		}
		return cells;
	}
```

Visualization:

![FaceIJ Expansion Using Width 4](images/cellwidth.png)


### Neighbors
Used by: 
*  https://github.com/kvey/cljpokego

```clojure
(defn get-cell-neighbors [cell-level cell]
  (let [out (java.util.ArrayList. [])]
    (.getAllNeighbors (.id cell) cell-level out)
    (map #(S2Cell. %) out)))

(defn get-cell-cursors-rect [cell-level lat lng]
  (let [c (S2Cell. (S2LatLng/fromDegrees lat lng))
        origin-cell (S2Cell. (.parent (.id c) cell-level) )
        query-set (atom [origin-cell])]
    (fn []
      (let [neigh (flatten (map (partial get-cell-neighbors cell-level) @query-set))]
        (reset! query-set (second (diff @query-set neigh)))
        (concat [origin-cell] neigh)))))
```

Visualizations:

![Neighbors Lookup size 15](images/cellsrect15.png)

![Neighbors Lookup size 18](images/cellsrect18.png)




### Private Implementation
Used by:
*  https://github.com/skiplagged/pokemongo-php

These just call a server somewhere else. 
Could be doing anything.


### Does Not Traverse
Used by:
* https://github.com/nabeelamjad/poke-api

Not really a used by. This just doesn't do traversal for you, byo cell_ids




## Cell Level Comparsion
### Cell Size 15
![Test](images/Selection_060.png)

### Cell Size 16
![Test](images/Selection_061.png)

### Cell Size 17
![Test](images/Selection_062.png)

### Cell Size 18
![Test](images/Selection_063.png)

### Cell Size 15 For Reference
![Test](images/Selection_064.png)

### Cell Size 18 When Tiled to The Same Area
![Test](images/Selection_065.png)

### Cell Size 17 When Tiled to The Same Area
![Test](images/Selection_066.png)

Cell Size 18 returns more results over the same area

I believe this actually has to do with Cell Size 18 getting around truncation of the responses. 