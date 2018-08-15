# Workflow manager

## Concept                                                                                                    
```                                                                               
           +--------------+                                                    
           |  smif-app    |                                                    
           +-------|------+                                                    
                   | http-api                                                  
                   |                                                           
                   |                                                           
           +-------|------+                                                    
  (cli)----| smif-manager |                                                    
           +-------|------+                                                    
                   | http-api                                                  
                   |                                                           
                   |                                                           
           +-------|------+                                                    
   cli ----| smif-runner  |                                                    
           +--------------+                                                    
```

### smif-app
- Configure a system-of-systems
- Start / stop Modelruns
- Visualise results

### smif-manager
- Manage dependencies between models
- Manage decision iterations
- Coordinate jobs and expose workflows to workers-pool

### smif-runner
- Runs jobs (workflows) and sends results back to smif-manager

```                                                                         
 Worker-pool                                                             
+-----------------------------------------------------------------------+
|                                                                       |
|   local-machine     ouce-cluster      dafni                           |
|  +-------------+   +-------------+   +-------------+ +-------------+  |
|  | smif-runner |   | smif-runner |   | smif-runner | | smif-runner |  |
|  +-------------+   +-------------+   +-------------+ +-------------+  |
|                    +-------------+   +-------------+ +-------------+  |
|                    | smif-runner |   | smif-runner | | smif-runner |  |
|                    +-------------+   +-------------+ +-------------+  |
|                                                                       |
+-----------------------------------------------------------------------+
```

## Detailed Design