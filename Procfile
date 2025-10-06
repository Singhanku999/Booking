
redis_cache: redis-server config/redis_cache.conf --port 14001
redis_queue: redis-server config/redis_queue.conf --port 12001

web: bench serve --port 8002




watch: bench watch

schedule: bench schedule

worker: bench worker 1>> logs/worker.log 2>> logs/worker.error.log


