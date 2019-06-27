```
{
  "data": null,
  "message": "Can only be called by the cluster ip or 127.0.0.1 or admin_ips(cfg.json),current ip:192.168.6.3",
  "status": "ok"
}

```
为了集群不被外部随便调用，获取或修改集群的配置信息等，增加了ip白名单访问限制，如果需要开放访问，请修改配置文件中的admin_ips选项。
