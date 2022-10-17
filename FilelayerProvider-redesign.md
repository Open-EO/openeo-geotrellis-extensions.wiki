Stages

1. Request information only
BBox or geometries
temporal extent
target crs + resolution

2. Fetch data from catalog

=> Determine tile layout

3. Create raster sources for catalog features
4. Clip raster sources to grid
5. Filter by geometries
6. Filter by mask keys
- Determine Partitioner

=> Update tile layout??

6. Handle overlap based on catalog feature info
7. Read MultibandTile from RasterSource based on SpacetimeKey 

Objects:
* Overlaps resolver
* CloudFilterStrategy
* CatalogClient
* DataCube
* Partitioner
* ProductCollection??