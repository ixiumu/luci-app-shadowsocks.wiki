当前的UCI配置文件根据类型可分为六类

## general 全局设置

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>startup_delay</td>
<td>自启动延迟时间（秒）</td>
</tr>
</tbody>
</table>

## transparent_proxy 透明代理

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>main_server</td>
<td>主服务器, 值为具体的 servers 节的名称, 如果为 `nil` 则停用透明代理</td>
</tr>
<tr>
<td>udp_relay_server</td>
<td>UDP 服务器, 选择后可启用 UDP 代理功能, `same` 表示使用 `main_server`
</td>
</tr>
<tr>
<td>local_port</td>
<td>透明代理所使用的本地端口</td>
</tr>
<tr>
<td>mtu</td>
<td>当前网络的 MTU 值</td>
</tr>
</tbody>
</table>

## socks5_proxy SOCKS5 代理

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>server</td>
<td>服务器, 值为具体的 servers 节的名称, 如果为 `nil` 则停用 SOCKS5 代理</td>
</tr>
<tr>
<td>local_port</td>
<td>SOCKS5 代理所使用的本地端口</td>
</tr>
<tr>
<td>mtu</td>
<td>当前网络的 MTU 值</td>
</tr>
</tbody>
</table>

## port_forward 端口转发

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>server</td>
<td>服务器, 值为具体的 servers 节的名称, 如果为 `nil` 则停用端口转发</td>
</tr>
<tr>
<td>local_port</td>
<td>端口转发所使用的本地端口</td>
</tr>
<tr>
<td>destination</td>
<td>目标地址, 注意是 `addr:port` 的格式</td>
</tr>
<tr>
<td>mtu</td>
<td>当前网络的 MTU 值</td>
</tr>
</tbody>
</table>

## servers 服务器配置

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>alias</td>
<td>可选, 服务器别名, 用于在服务器选择列表中显示</td>
</tr>
<tr>
<td>auth</td>
<td>一次验证开关 `[0.关闭 1.开启]`, 需要服务端同时支持此功能</td>
</tr>
<tr>
<td>server</td>
<td>服务器 IP 地址</td>
</tr>
<tr>
<td>server_port</td>
<td>服务器端口</td>
</tr>
<tr>
<td>timeout</td>
<td>连接超时</td>
</tr>
<tr>
<td>password</td>
<td>密码</td>
</tr>
<tr>
<td>key</td>
<td>直接密钥, 为 base64 字符串</td>
</tr>
<tr>
<td>encrypt_method</td>
<td>[加密方式](https://github.com/shadowsocks/luci-app-shadowsocks/wiki/Encrypt-method)</td>
</tr>
<tr>
<td>plugin</td>
<td>[插件名称](https://github.com/shadowsocks/shadowsocks-org/issues/28)</td>
</tr>
<tr>
<td>plugin_opts</td>
<td>[插件参数](https://github.com/shadowsocks/shadowsocks-org/issues/28)</td>
</tr>
</tbody>
</table>

## access_control 访问控制 ([参考链接](https://github.com/shadowsocks/luci-app-shadowsocks/wiki/LuCI-Access-Control))

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>wan_bp_list</td>
<td>被忽略 IP 列表, 可使用 CHNRoute 格式的文件或者 `/dev/null`
</td>
</tr>
<tr>
<td>wan_bp_ips</td>
<td>额外被忽略的 WAN IP, 设置多个时使用 `add_list` 选项</td>
</tr>
<tr>
<td>wan_fw_list</td>
<td>强制走代理的 IP 列表, 可以是 `/dev/null`
</td>
</tr>
<tr>
<td>wan_fw_ips</td>
<td>强制走代理的 WAN IP, 设置多个时使用 `add_list` 选项</td>
</tr>
<tr>
<td>self_proxy</td>
<td>路由器自身 TCP 流量是否走 ss 代理 `[0.不使用代理 1.正常代理 2.全局代理]`
</td>
</tr>
<tr>
<td>lan_ifaces</td>
<td>内网接口名称, 多个值使用空格隔开</td>
</tr>
<tr>
<td>lan_target</td>
<td>内网默认代理类型, [SS_SPEC_WAN_AC.正常代理 RETURN.直接连接 SS_SPEC_WAN_FW.全局代理]</td>
</tr>
<tr>
<td>ipt_ext</td>
<td>iptables 的附加参数, 请小心设置</td>
</tr>
</tbody>
</table>

## lan_hosts 内网主机 ([参考链接](https://github.com/shadowsocks/luci-app-shadowsocks/wiki/LuCI-Access-Control))

<table>
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>enable</td>
<td>是否启用此条规则 `[0.禁用 1.启用]`
</td>
</tr>
<tr>
<td>host</td>
<td>主机 IP</td>
</tr>
<tr>
<td>type</td>
<td>代理类型, `[b.直接连接 g.全局代理 n.正常代理]`
</td>
</tr>
</tbody>
</table>
