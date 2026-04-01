# winn-redis

Redis client package for [Winn](https://github.com/gregwinn/winn-lang).

## Install

```sh
winn add redis
```

## Usage

```winn
Redis.configure(%{url: "redis://localhost:6379"})

Redis.set("key", "value")
Redis.set("key", "value", %{ttl: 900})
{:ok, value} = Redis.get("key")
Redis.delete("key")
Redis.exists?("key")
Redis.incr("counter")
```

## License

MIT
