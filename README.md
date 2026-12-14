# TinyOS
TinyGoを基幹に置いた組み込みOS

## ディレクトリ構成

```text
TinyOS/
├── go.mod                      # module tinyos
├── hal/                        # インターフェース定義（実装非依存）
│   ├── hal.go                  # UART, GPIO, Flash, Timer, IRQ
│   └── host/                   # PC用のfake実装
├── kernel/                     # 全部Go
│   ├── ipc/                    # エンドポイント, メッセージ, request/reply
│   ├── supervisor/             # サービス登録・起動・監視
│   └── mem/                    # プール, 予算管理
├── services/                   # 全部Go（goroutine）
│   ├── logger/
│   ├── uart/
│   ├── gpio/
│   └── fs/
├── abi/                        # メッセージ型（Goの型定義が唯一の真実）
├── firmware/
│   ├── esp32/
│   │   ├── main.go             # supervisorを起動しhal/esp32を注入
│   │   ├── hal.go              # machine.UART / machine.Pin の実装
│   │   ├── c/                  # ← 最小限。flash stub, 必要ならtimer ISR
│   │   └── Makefile
│   └── host/
│       └── main.go             # PCで同じサービスを動かす
├── tests/                      # go test -race
├── tools/
├── docs/
│   └── adr/                    # 設計判断と C vs Go の計測
└── README.md
```
