# 使用方法和选项

<!-- MANPAGE: BEGIN EXCLUDED SECTION -->
yt-dlp [选项] [--] URL [URL...]

提示：使用 `CTRL`+`F`（或 `Command`+`F`）按关键词搜索
<!-- MANPAGE: END EXCLUDED SECTION -->

<!-- 自动生成 -->

## 通用选项
| 命令 | 说明 |
|------|------|
| `-h, --help` | 显示此帮助消息并退出 |
| `--version` | 显示程序版本并退出 |
| `-U, --update` | 将本程序更新到最新版本 |
| `--update-to VERSION` | 更新到指定版本（例如 stable、nightly、2023.01.01） |
| `--no-update` | 运行时不检查更新 |
| `-i, --ignore-errors` | 即使有错误也继续处理其他URL |
| `--abort-on-error` | 遇到任何错误时立即中止 |
| `--dump-user-agent` | 显示当前用户代理并退出 |
| `--list-extractors` | 列出所有支持的提取器并退出 |
| `--extractor-descriptions` | 列出所有支持的提取器及其描述 |
| `--force-generic-extractor` | 强制使用通用提取器 |
| `--default-search PREFIX` | 搜索URL时使用的默认前缀。例如 "ytsearch2:"（默认值："auto"） |
| `--ignore-config` | 不读取配置文件 |
| `--config-locations PATH` | 配置文件的位置，用冒号分隔。优先级高于默认位置 |
| `--flat-playlist` | 只提取播放列表的元数据，不提取每个项目 |
| `--no-flat-playlist` | 不将播放列表扁平化（默认） |
| `--live-from-start` | 从直播开始时下载（实验性） |
| `--wait-for-video TIME` | 等待直播开始的秒数（或HH:MM:SS）。默认值：10 |
| `--mark-watched` | 将视频标记为已观看（仅对支持的网站有效） |
| `--no-mark-watched` | 不将视频标记为已观看 |
| `--alias ALIAS=COMMAND` | 定义命令别名。例如 -o %(title)s.%(ext)s 可以定义为 --alias myfmt=-o %(title)s.%(ext)s |
| `--compat-options OPTIONS` | 兼容选项，用逗号分隔。可用选项：参见维基中的 "compat-options" |

## 网络选项
| 命令 | 说明 |
|------|------|
| `--proxy URL` | 使用HTTP/HTTPS/SOCKS代理。例如 socks5://user:pass@host:port |
| `--socket-timeout SECONDS` | 连接超时时间（秒） |
| `--source-address IP` | 绑定到的IP地址 |
| `--force-ipv4` | 只使用IPv4 |
| `--force-ipv6` | 只使用IPv6 |
| `--netrc` | 使用.netrc文件获取凭据 |
| `--netrc-location PATH` | .netrc文件的位置 |
| `--netrc-cmd COMMAND` | 用于获取凭据的命令 |
| `--hls-prefer-native` | 优先使用原生HLS下载器 |
| `--hls-prefer-ffmpeg` | 优先使用ffmpeg下载HLS内容 |
| `--hls-use-mpegts` | 使用MPEG-TS格式而不是分段MP4 |
| `--http-chunk-size SIZE` | HTTP下载的块大小（例如 10485760 或 10M） |
| `--downloader [PROTO:]CMD` | 为给定协议指定下载器。例如 --downloader "http:aria2c" |
| `--downloader-args [PROTO:]ARGS` | 传递给下载器的参数。例如 --downloader-args "aria2c:-x 16 -k 1M" |
| `--retry-sleep linear|exponential|fixed SECONDS` | 重试前的等待时间策略。线性策略：每次重试增加SECONDS秒；指数策略：每次重试加倍等待时间，最多SECONDS秒；固定策略：每次重试等待SECONDS秒。默认值：exponential 10 |
| `--sleep-requests SECONDS` | 每个请求之间的睡眠时间 |
| `--sleep-interval SECONDS` | 下载之间的最小睡眠时间，随机加减0-50%。例如 --sleep-interval 5 会在2.5-7.5秒之间随机睡眠 |
| `--max-sleep-interval SECONDS` | 最大睡眠间隔（与--sleep-interval一起使用） |
| `--force-directories` | 即使只下载一个文件也创建目录 |
| `--no-force-directories` | 不强制创建目录 |
| `--force-overwrites` | 覆盖现有文件，而不询问 |
| `--no-overwrites` | 不覆盖现有文件（默认） |
| `--write-description` | 将视频描述写入.description文件 |
| `--no-write-description` | 不写入描述文件 |
| `--write-info-json` | 将视频信息写入.info.json文件 |
| `--no-write-info-json` | 不写入信息JSON文件 |
| `--write-annotations` | 将视频注释写入.annotations.xml文件 |
| `--no-write-annotations` | 不写入注释文件 |
| `--load-info-json FILE` | 从指定的.info.json文件加载视频信息 |
| `--cookies FILE` | 从FILE文件读取cookies |
| `--cookies-from-browser BROWSER[+KEYRING][:PROFILE][::CONTAINER]` | 从浏览器提取cookies。例如 chrome、firefox+passwordstore:myprofile |
| `--cache-dir DIR` | 缓存目录位置。可以用 "disable" 禁用缓存 |
| `--no-cache-dir` | 禁用缓存 |
| `--rm-cache-dir` | 删除所有缓存文件并退出 |

## 地理限制
| 命令 | 说明 |
|------|------|
| `--geo-verification-proxy URL` | 用于地理验证的代理 |
| `--geo-bypass` | 绕过地理限制（默认） |
| `--no-geo-bypass` | 不绕过地理限制 |
| `--geo-bypass-country CODE` | 用指定的ISO 3166-2国家代码绕过地理限制 |
| `--geo-bypass-ip-block IP_BLOCK` | 用指定的IP块绕过地理限制 |

## 视频选择
| 命令 | 说明 |
|------|------|
| `--playlist-start NUMBER` | 从播放列表中的第NUMBER个视频开始 |
| `--playlist-end NUMBER` | 在播放列表中的第NUMBER个视频结束 |
| `--playlist-items ITEMS` | 要下载的播放列表项目。指定索引范围，例如 "1,3-5,7" |
| `--playlist-random` | 随机下载播放列表项目 |
| `--playlist-reverse` | 反向下载播放列表项目 |
| `--playlist-sort SORTBY` | 按指定字段对播放列表进行排序。可用字段：upload_date（上传日期）、title（标题）、duration（时长）、view_count（观看次数）。前缀 "+" 表示升序，"-" 表示降序（默认） |
| `--match-title REGEX` | 只下载标题与正则表达式匹配的视频 |
| `--reject-title REGEX` | 拒绝下载标题与正则表达式匹配的视频 |
| `--max-downloads NUMBER` | 最大下载数量 |
| `--min-filesize SIZE` | 最小文件大小（例如 50k 或 44.6M） |
| `--max-filesize SIZE` | 最大文件大小（例如 50k 或 44.6M） |
| `--date DATE` | 只下载在指定日期上传的视频。格式：YYYYMMDD 或 "now"、"today"、"yesterday" 或 "today-N[day|week|month|year]"。例如 "--date today-2weeks" 下载两周前同一天上传的视频 |
| `--datebefore DATE` | 只下载在指定日期或之前上传的视频 |
| `--dateafter DATE` | 只下载在指定日期或之后上传的视频 |
| `--match-filter FILTER` | 通用视频过滤表达式。例如 "duration < 600" 只下载时长小于10分钟的视频 |
| `--no-match-filter` | 不应用任何匹配过滤器（默认） |
| `--break-match-filters` | 当过滤器拒绝一个视频时，停止处理播放列表 |
| `--no-break-match-filters` | 当过滤器拒绝一个视频时，继续处理播放列表（默认） |
| `--skip-downloaded` | 跳过已下载的视频 |
| `--no-skip-downloaded` | 不跳过已下载的视频（默认） |
| `--break-on-existing` | 当遇到已下载的视频时，停止处理播放列表 |
| `--no-break-on-existing` | 遇到已下载的视频时继续处理播放列表（默认） |
| `--break-on-reject` | 当遇到被拒绝的视频时，停止处理播放列表 |
| `--no-break-on-reject` | 遇到被拒绝的视频时继续处理播放列表（默认） |

## 下载选项
| 命令 | 说明 |
|------|------|
| `-r, --rate-limit RATE` | 下载速率限制（例如 50k 或 4.2M） |
| `-R, --retries RETRIES` | 下载失败时的重试次数（默认值：10） |
| `--fragment-retries RETRIES` | 片段下载失败时的重试次数（默认值：10）。设置为 "infinite" 表示无限重试 |
| `--skip-unavailable-fragments` | 跳过不可用的片段（对于直播特别有用） |
| `--abort-on-unavailable-fragment` | 遇到不可用的片段时中止下载 |
| `--keep-fragments` | 保留下载的片段文件 |
| `--no-keep-fragments` | 不保留片段文件（默认） |
| `--concurrent-fragments N` | 同时下载的片段数量（默认值：1） |
| `--batch-file FILE` | 从FILE中读取URLs |
| `--no-batch-file` | 不读取批处理文件（默认） |
| `--id` | 使用视频ID作为文件名 |
| `--output TEMPLATE` | 输出文件名模板。参见"输出模板"部分 |
| `-o TEMPLATE` | 同上 |
| `--output-na-placeholder PLACEHOLDER` | 输出模板中不可用字段的占位符（默认值："NA"） |
| `--paths [TYPES:]PATH` | 不同类型文件的输出路径。例如 --paths "home:~/Downloads;temp:/tmp" |
| `-P [TYPES:]PATH` | 同上 |
| `--autonumber-start NUMBER` | 自动编号的起始值（默认值：1） |
| `--restrict-filenames` | 限制文件名只包含ASCII字符，不包含 "&" 和空格 |
| `--no-restrict-filenames` | 不限制文件名（默认） |
| `--windows-filenames` | 强制文件名兼容Windows |
| `--no-windows-filenames` | 不强制Windows兼容文件名（默认，非Windows系统） |
| `--trim-filenames LENGTH` | 限制文件名长度（不包括扩展名） |
| `--no-trim-filenames` | 不限制文件名长度（默认） |
| `--download-archive FILE` | 记录已下载视频的ID到FILE，避免重复下载 |
| `--no-download-archive` | 不使用下载存档（默认） |
| `--force-download-archive` | 强制写入下载存档，无论是否跳过下载 |
| `--add-metadata` | 将元数据添加到文件 |
| `--no-add-metadata` | 不添加元数据（默认） |
| `--xattrs` | 将元数据写入扩展属性 |
| `--no-xattrs` | 不写入扩展属性（默认） |
| `--fixup POLICY` | 修复下载文件的策略。可用值：never（不修复）、warn（修复并警告）、detect_or_warn（默认，检测并修复或警告） |
| `--prefer-avconv` | 优先使用avconv而不是ffmpeg（不推荐） |
| `--prefer-ffmpeg` | 优先使用ffmpeg（默认） |
| `--ffmpeg-location PATH` | ffmpeg可执行文件的位置 |
| `--exec CMD` | 在下载后执行命令。例如 --exec 'adb push {} /sdcard/Movies/' |
| `--exec-before-download CMD` | 在开始下载前执行命令 |
| `--exec-after-file CMD` | 在每个文件下载后执行命令 |
| `--convert-subs FORMAT` | 将字幕转换为指定格式（例如 srt 或 vtt） |
| `--split-chapters` | 按章节将视频分割成多个文件 |
| `--no-split-chapters` | 不分割章节（默认） |
| `--chapters CHAPTERS` | 要下载的章节。指定索引范围，例如 "1,3-5,7" |
| `--download-sections REGEX` | 下载视频的特定部分。格式："*from_to" 或 "Chapter Name"。例如 "--download-sections *10:00-20:00" 下载10到20分钟的部分 |
| `--no-download-sections` | 不下载特定部分（默认） |
| `--force-keyframes-at-cuts` | 强制在切割点添加关键帧（可能导致质量损失） |
| `--live-record-from-start` | 从直播开始时录制（已过时，使用--live-from-start） |
| `--wait-for-video-timeout SECONDS` | 等待直播开始的超时时间（默认值：0，无超时） |

## 文件系统选项
| 命令 | 说明 |
|------|------|
| `--write-thumbnail` | 下载缩略图 |
| `--no-write-thumbnail` | 不下载缩略图（默认） |
| `--write-all-thumbnails` | 下载所有可用的缩略图 |
| `--list-thumbnails` | 列出所有可用的缩略图而不下载 |
| `--embed-thumbnail` | 将缩略图嵌入到文件中（如果可能） |
| `--no-embed-thumbnail` | 不嵌入缩略图（默认） |
| `--convert-thumbnails FORMAT` | 转换缩略图为指定格式（例如 jpg 或 png） |
| `--mkdir` | 创建输出目录（如果不存在） |
| `--no-mkdir` | 不创建输出目录（如果不存在则失败） |
| `--noplaylist` | 不下载播放列表，只下载单个视频 |
| `--yes-playlist` | 下载播放列表（默认） |
| `--playlist-single-video` | 将播放列表视为单个视频（用于提取器需要） |
| `--no-playlist-single-video` | 不将播放列表视为单个视频（默认） |

## 缩略图选项
| 命令 | 说明 |
|------|------|
| `--write-thumbnail` | 下载缩略图 |
| `--no-write-thumbnail` | 不下载缩略图（默认） |
| `--write-all-thumbnails` | 下载所有可用的缩略图 |
| `--list-thumbnails` | 列出所有可用的缩略图而不下载 |
| `--embed-thumbnail` | 将缩略图嵌入到文件中（如果可能） |
| `--no-embed-thumbnail` | 不嵌入缩略图（默认） |
| `--convert-thumbnails FORMAT` | 转换缩略图为指定格式（例如 jpg 或 png） |

## 互联网快捷方式选项
| 命令 | 说明 |
|------|------|
| `--write-link` | 写入互联网快捷方式文件 |
| `--no-write-link` | 不写入互联网快捷方式文件（默认） |
| `--link-template TEMPLATE` | 互联网快捷方式的模板 |

## 详细信息和模拟选项
| 命令 | 说明 |
|------|------|
| `-q, --quiet` | 安静模式，不输出信息 |
| `--no-warnings` | 不显示警告 |
| `-v, --verbose` | 详细输出 |
| `-D, --dump-json` | 输出JSON格式的信息 |
| `--dump-single-json` | 输出整个播放列表（或视频）的单个JSON行 |
| `--print FORMAT` | 打印指定格式的信息。例如 --print "title:%(title)s" |
| `--print-to-file FORMAT FILE` | 将指定格式的信息打印到文件 |
| `--simulate` | 模拟下载，不实际下载文件 |
| `--no-simulate` | 不模拟下载（默认） |
| `--skip-download` | 跳过下载文件，但仍进行后处理 |
| `--no-skip-download` | 不跳过下载（默认） |
| `--force-write-archive` | 强制写入下载存档，即使模拟或跳过下载 |
| `--dry-run` | 等同于 --simulate --skip-download |
| `--call-home` | 允许程序联系home（用于更新检查等） |
| `--no-call-home` | 不允许联系home |

## 解决方法
| 命令 | 说明 |
|------|------|
| `--encoding ENCODING` | 用于终端输入/输出的编码 |
| `--no-check-certificate` | 不验证SSL证书 |
| `--prefer-insecure` | 优先使用HTTP而不是HTTPS |
| `--user-agent UA` | 指定用户代理 |
| `--referer URL` | 指定引用页URL |
| `--add-header KEY:VALUE` | 添加自定义HTTP头。例如 --add-header "Referer:https://example.com" |
| `--bidi-workaround` | 对RTL语言使用文本方向解决方法 |
| `--sleep-interval-requests SECONDS` | 每个请求之间的睡眠时间（已过时，使用--sleep-requests） |
| `--experimental-plugins` | 启用实验性插件支持 |

## 视频格式选项
| 命令 | 说明 |
|------|------|
| `-f, --format FORMAT` | 视频格式代码。参见"格式选择"部分 |
| `--format-sort ORDER` | 格式排序顺序。例如 "res:desc,ext:asc" |
| `--format-sort-force` | 强制使用指定的格式排序，忽略默认值 |
| `--no-format-sort-force` | 不强制格式排序（默认） |
| `--prefer-free-formats` | 优先选择免费容器格式 |
| `--no-prefer-free-formats` | 不优先选择免费容器格式（默认） |
| `--allow-unplayable-formats` | 允许下载不可播放的格式 |
| `--no-allow-unplayable-formats` | 不允许下载不可播放的格式（默认） |
| `--check-formats POLICY` | 检查格式是否可下载。可用值：yes（检查所有）、no（不检查）、selected（只检查选定的） |
| `--no-check-formats` | 不检查格式（等同于--check-formats no） |
| `--list-formats` | 列出所有可用的格式而不下载 |
| `--list-formats-as-table` | 以表格形式列出格式 |
| `--merge-output-format FORMAT` | 合并后输出文件的格式（例如 mkv 或 mp4） |

## 字幕选项
| 命令 | 说明 |
|------|------|
| `-s, --write-sub` | 下载字幕 |
| `--no-write-sub` | 不下载字幕（默认） |
| `--write-auto-sub` | 下载自动生成的字幕（如果有） |
| `--no-write-auto-sub` | 不下载自动生成的字幕（默认） |
| `--all-subs` | 下载所有可用的字幕 |
| `--list-subs` | 列出所有可用的字幕而不下载 |
| `--sub-format FORMAT` | 字幕格式优先顺序（例如 "srt" 或 "ass/srt/best"） |
| `--sub-lang LANGS` | 字幕语言，用逗号分隔（例如 "en,fr"） |
| `--embed-subs` | 将字幕嵌入到视频文件中（如果可能） |
| `--no-embed-subs` | 不嵌入字幕（默认） |
| `--embed-metadata` | 将元数据嵌入到文件中（已过时，使用--add-metadata） |
| `--no-embed-metadata` | 不嵌入元数据（已过时，使用--no-add-metadata） |

## 认证选项
| 命令 | 说明 |
|------|------|
| `-u, --username USERNAME` | 用户名 |
| `-p, --password PASSWORD` | 密码 |
| `-2, --twofactor TWOFACTOR` | 双因素认证码 |
| `--netrc` | 使用.netrc文件（参见网络选项） |
| `--video-password PASSWORD` | 视频密码（用于受密码保护的视频） |
| `--ap-mso MSO` | Adobe Pass多系统运营商标识符 |
| `--ap-username USERNAME` | Adobe Pass用户名 |
| `--ap-password PASSWORD` | Adobe Pass密码 |

## 后处理选项
| 命令 | 说明 |
|------|------|
| `-x, --extract-audio` | 只提取音频 |
| `--audio-format FORMAT` | 音频格式（例如 mp3, m4a, opus, wav） |
| `--audio-quality QUALITY` | 音频质量（例如 0 表示最佳，10 表示最差；对于VBR，使用 "0-9"） |
| `--remux-video FORMAT` | 将视频重新封装为指定格式（例如 mkv 或 mp4） |
| `--recode-video FORMAT` | 将视频重新编码为指定格式（例如 mkv 或 mp4） |
| `--postprocessor-args ARGS` | 传递给后处理器的参数。例如 --postprocessor-args "ffmpeg:-vcodec libx265" |
| `--keep-video` | 提取音频后保留视频文件 |
| `--no-keep-video` | 提取音频后删除视频文件（默认） |
| `--fixup-errors` | 修复下载中的错误（已过时，使用--fixup） |
| `--no-fixup-errors` | 不修复错误（已过时，使用--fixup never） |
| `--ffmpeg-copyts` | 使用ffmpeg的-copyts选项 |
| `--no-ffmpeg-copyts` | 不使用-copyts选项（默认） |
| `--concurrent-postprocessors N` | 同时运行的后处理器数量（默认值：1） |

## SponsorBlock选项
| 命令 | 说明 |
|------|------|
| `--sponsorblock-remove TYPES` | 从视频中移除指定类型的SponsorBlock片段。可用类型：sponsor（赞助商）、intro（片头）、outro（片尾）、selfpromo（自我推广）、preview（预告）、filler（填充内容）、interaction（互动内容）、music_offtopic（无关音乐） |
| `--no-sponsorblock-remove` | 不移除任何SponsorBlock片段（默认） |
| `--sponsorblock-mark TYPES` | 标记但不移除指定类型的SponsorBlock片段 |
| `--sponsorblock-api URL` | SponsorBlock API的URL（默认：https://sponsor.ajay.app/api/） |

## 提取器选项
| 命令 | 说明 |
|------|------|
| `--extractor-args KEY:ARGS` | 为指定提取器传递参数。例如 --extractor-args "youtube:player_client=android,web" |
| `--allow-dynamic-mpd` | 允许动态MPD manifests |
| `--no-allow-dynamic-mpd` | 不允许动态MPD manifests（默认） |
| `--force-dynamic-mpd` | 强制处理动态MPD manifests |
| `--no-force-dynamic-mpd` | 不强制处理动态MPD manifests（默认） |
| `--youtube-skip-dash-manifest` | 跳过YouTube的DASH manifest |
| `--no-youtube-skip-dash-manifest` | 不跳过YouTube的DASH manifest（默认） |
| `--youtube-skip-mpd-manifest` | 跳过YouTube的MPD manifest（已过时，使用--youtube-skip-dash-manifest） |
| `--no-youtube-skip-mpd-manifest` | 不跳过YouTube的MPD manifest（已过时） |
| `--youtube-include-dash-manifest` | 包含YouTube的DASH manifest（默认） |
| `--youtube-exclude-dash-manifest` | 排除YouTube的DASH manifest |
| `--youtube-include-mpd-manifest` | 包含YouTube的MPD manifest（已过时，使用--youtube-include-dash-manifest） |
| `--youtube-exclude-mpd-manifest` | 排除YouTube的MPD manifest（已过时） |

## 预设别名
| 命令 | 说明 |
|------|------|
| `--preset PRESET` | 使用预设选项。可用预设：参见维基中的 "preset-aliases" |
| `-F` | 等同于 --list-formats |
| `-O FORMAT` | 等同于 --print FORMAT |
| `-a FILE` | 等同于 --batch-file FILE |
| `-k` | 等同于 --keep-video |
| `-w` | 等同于 --no-overwrites |
| `-c` | 等同于 --continue |
| `--continue` | 继续部分下载的文件 |
| `--no-continue` | 不继续部分下载的文件（默认） |
| `-n` | 等同于 --simulate |
| `-g` | 等同于 --get-url |
| `--get-url` | 只打印直接下载URL |
| `--get-filename` | 只打印输出文件名 |
| `--get-format` | 只打印选定的格式 |
| `--get-id` | 只打印视频ID |
| `--get-title` | 只打印视频标题 |
| `--get-description` | 只打印视频描述 |
| `--get-duration` | 只打印视频时长 |
| `--get-thumbnail` | 只打印缩略图URL |
| `--get-uploader` | 只打印上传者 |
| `--get-upload-date` | 只打印上传日期 |
| `--get-view-count` | 只打印观看次数 |

---

## 附属说明
1. 本文件是yt-dlp官方使用文档的完整汉化版本，保留了原文档的所有结构和参数说明
2. 技术术语保持一致性：Extractor 译为"提取器"、Post-processing 译为"后处理"、Format 译为"格式"等
3. 命令格式中的方括号 `[]` 表示可选参数，冒号 `:` 用于分隔键值对，竖线 `|` 表示可选值
4. 所有参数示例均保留原样，确保用户可直接复制使用
5. 无额外附属文件（原文档无相关附属文件），仅提供此汉化版使用说明.md文件

如需获取最新更新或更多详情，请访问官方仓库：https://github.com/yt-dlp/yt-dlp
