# Welcome to the recast.js wiki!

# API

`new Recast()` Create a new instance

## General
* [recast.settings](API#recast.settings) - Apply new navigation mesh settings
* [recast.OBJLoader](API#recast.OBJLoader) - Load an `.obj` file
* [recast.OBJDataLoader](API#recast.OBJLoader) - Load an `OBJ` content
* [recast.buildSolo](API#recast.buildSolo) - Build a single-object navigation mesh
* [recast.buildTiled](API#recast.buildTiled) - Build a tiled navigation mesh

## Basic navmesh operations
* [recast.getRandomPoint](API#recast.getRandomPoint) - Get a random navigable position
* [recast.findNearestPoint](API#recast.findNearestPoint) - Find the nearest navigable point
* [recast.findNearestPoly](API#recast.findNearestPoly) - Find the nearest navigable polygon
* [recast.queryPolygons](API#recast.queryPolygons) - Find nearest polygons
* [recast.setPolyFlags](API#recast.setPolyFlags) - Set flags on nearest polygons
* [recast.setPolyFlagsByRef](API#recast.setPolyFlagsByRef) - Set flags on a single polygon
* [recast.findPath](API#recast.findPath) - Find a path between two points

## basic agents operations
* [recast.addAgent](API#recast.addAgent) - Add an agent
* [recast.updateCrowdAgentParameters](API#recast.updateCrowdAgentParameters) - Add an agent settings
* [recast.removeCrowdAgent](API#recast.removeCrowdAgent) - Remove an agent

## Crowd
* [recast.initCrowd](API#recast.initCrowd) - Initialize the crowd system
* [recast.crowdRequestMoveTarget](API#recast.crowdRequestMoveTarget) - Set an agent's destination
* [recast.crowdUpdate](API#recast.crowdUpdate) - Update the crowd system
* [recast.crowdGetActiveAgents](API#recast.crowdGetActiveAgents) - Retrieve all crowd agents
* [recast.requestMoveVelocity](API#recast.requestMoveVelocity) - Set an agent's velocity

## Temporary obstacles
* [recast.addTempObstacle](API#recast.addTempObstacle) - Add a temporary obstacle
* [recast.removeTempObstacle](API#recast.removeTempObstacle) - Remove a temporary obstacle
* [recast.getAllTempObstacles](API#recast.getAllTempObstacles) - Retrieve all temporary obstacles
* [recast.clearAllTempObstacles](API#recast.clearAllTempObstacles) - Remove all temporary obstacles

## Off-mesh connections
* [recast.addOffMeshConnection](API#recast.addOffMeshConnection) - Add an off-mesh connection

