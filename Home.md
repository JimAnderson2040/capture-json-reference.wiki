## Capture Object Hierarchy in CupixWorks
Capture
> Area
> > Cluster
> > > Pano
* Areas under a capture should be grouped by a level that is a part of the project template. Therefore, an area should have both a level and a cluster as parents.
* Pano's global position and orientation can be obtained by:
  * [TMa] x [TMc] x [TMp] x `Pano Sphere at (0,0,0)`
  * [TMa] = area transformation w.r.t. the global coordinate system (currently the only elevation of area's level is supported)
  * [TMc] = cluster transformation w.r.t its area
  * [TMp] = pano transformation w.r.t its cluster

## JSON Format Overview
```yaml
{
  "version": string,
  "metadata": metadata,
  "levels": level[],
  "captures": capture[],
  "areas": area[],
  "clusters": cluster[],
  "panos": pano[],
  "pointclouds": pointcloud[]
}
```
* **version** should be '2008-12'.
* **pano** array should contain two or more pano objects.
* **pointcloud** array is NOT supported yet.
* Each object in an array should store the parent's **sid** to represent the capture object hierarchy.

## sid
**sid** is an object ID that should be unique within a JSON file. **sid**s are temporarily used to parse a JSON file and build the object hierarchy, and our server will create new globally unique IDs after parsing is complete.     

## Metadata
```yaml
{
  "unit": string,
  "coordinate": string
}
```
* **unit** should `meter` (`foot` `inch` `kilometer ` and `mile` will be supported soon.)
* **coordinate** should be `cupix`.
  * `cupix` The right-handed coordinate system in which the direction of the z-axis is the opposite of the gravitational direction.

## Level
```yaml
{
  "sid": string,
  "name": string,
  "elevation":  number,
  "ceiling_height": number,
  "metadata": object metadata
}
```
* **ceiling_height** is currently not in use and only for future use.

## Capture
```yaml
{
  "sid": string,
  "name": string,
  "captured_at": date,
  "metadata": object metadata
}
```
* **captured_at** should be written in a standard date format. For example, [ISO-8061](https://en.wikipedia.org/wiki/ISO_8601) date format like `2015-03-04T00:00:00.000Z`
## Area
```yaml
{
  "sid": string,
  "name": string,
  "level_sid": string,
  "capture_sid": string
}
```
* **level_sid** is the sid of the parent level.
* **capture_sid** is the sid of the parent capture.

## Cluster
```yaml
{
  "sid": string,
  "name": string,
  "area_sid": string,
  "transformation": transformation
}
```
* **area_sid** is the sid of the parent area.
* **transformation** is a transformation object representing the transformation of the cluster w.r.t the parent area.

## Pano
```yaml
{
  "sid": string,
  "filename": string,
  "area_sid": string,
  "cluster_sid": string,
  "transformation": transformation
}
```
* **area_sid** is the sid of the parent area.
* **cluster_sid** is the sid of the parent cluster.
* **transformation** is a transformation object representing the transformation of the pano w.r.t the parent cluster.

## Pointcloud
`NOT SUPPORTED YET`

## Transformation
```yaml
{
  "matrix": number[],
  "translation": number[],
  "quaternion": number[]
}
```
* **matrix** is an array of 16 numbers representing 4x4 transformation matrix.
* **translation** is an array of 3 numbers representing the (x,y,z) translation. (0,0,0) is the default values if not presented.
* **quaternion** is an array of 4 numbers representing the (x,y,z,w) quaternion rotation. (0,0,0,1) is the default values if not presented.
* If **matrix** is presented, **translation** and **quaternion** are ignored.
* If **matrix** is NOT presented, **translation** and **quaternion** are used.
* None of **matrix**, **translation**, or **quaternion** is required.

## Object Metadata
```yaml
{
  "skip_creation_if_name_matches": boolean
}
```
* If **skip_creation_if_name_matches** is true, a server-side entity will not be created when there exists the same type of entity with the object name on the server.

## Example
```yaml
{
    "version": "2020-08-12",
    "metadata": {
        "unit": "meter",
        "coordinate": "cupix"
    },
    "levels": [{
            "sid": "lv-1",
            "name": "1F",
            "elevation": "0",
            "ceiling_height": "3500",
            "metadata": {
                "skip_creation_if_name_matches": "true"
            }
        },
        {
            "sid": "lv-2",
            "name": "2F",
            "elevation": "3500",
            "ceiling_height": "3500",
            "metadata": {
                "skip_creation_if_name_matches": "true"
            }
        }
    ],
    "captures": [{
        "sid": "cp-1",
        "name": "2020. 08. 21.",
        "captured_at": "2020-08-21T12:00:00.000Z",
        "metadata": {
            "skip_creation_if_name_matches": "true"
        }
    }],
    "areas": [{
            "sid": "ar-1",
            "name": "Area1",
            "level_sid": "lv-1",
            "capture_sid": "cp-1"
        },
        {
            "sid": "ar-2",
            "name": "Area2",
            "level_sid": "lv-2",
            "capture_sid": "cp-1"
        }
    ],
    "clusters": [{
            "sid": "cl-1",
            "name": "Cluster1",
            "area_sid": "ar-1",
            "transformation": {}
        },
        {
            "sid": "cl-2",
            "name": "Cluster2",
            "area_sid": "ar-2",
            "transformation": {}
        }
    ],
    "panos": [{
            "sid": "pa0",
            "filename": "Photos/R0010078.JPG",
            "area_sid": "ar-1",
            "cluster_sid": "cl-1",
            "transformation": {
                "matrix": [
                    "1",
                    "0",
                    "0" ,
                    "0",
                    "0",
                    "1",
                    "0 ",
                    "0",
                    "0",
                    "0",
                    "1",
                    "0",
                    "0",
                    "0",
                    "0",
                    "1"
                ],
                "translation": [
                    "122.110740662",
                    "10.758515358",
                    "0.0"
                ],
                "quaternion": [
                    "0.0",
                    "0.0",
                    "0.136492892587",
                    "0.990641050166"
                ]
            }
        },
        {
            "sid": "pa1",
            "filename": "Photos/R0010080.JPG",
            "area_sid": "ar-1",
            "cluster_sid": "cl-1",
            "transformation": {}
        },
        {
            "sid": "pa2",
            "filename": "Photos/R0010082.JPG",
            "area_sid": "ar-1",
            "cluster_sid": "cl-1",
            "transformation": {
                "translation": [
                    "158.681488037",
                    "21.048664093",
                    "0.0"
                ],
                "quaternion": [
                    "0.0",
                    "0.0",
                    "0.178423983551",
                    "0.983953699162"
                ]
            }
        },
        {
            "sid": "pa3",
            "filename": "Photos/R0010084.JPG",
            "area_sid": "ar-1",
            "cluster_sid": "cl-1",
            "transformation": {
                "translation": [
                    "174.10975647",
                    "26.3997898102",
                    "0.0"
                ],
                "quaternion": [
                    "0.0",
                    "0.0",
                    "0.169977121395",
                    "0.985448008878"
                ]
            }
        }
    ],
    "pointclouds": []
}
```
