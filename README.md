# SimpleEconomy

Safe, simple money for Paper servers. It works with every plugin that supports Vault, so shops, jobs and land plugins can use it right away.

| Richest players | Money history |
|:---:|:---:|
| ![The /baltop menu with player heads](docs/images/baltop.png) | ![The history menu, showing an import from EssentialsX](docs/images/history.png) |

![A bank note worth $1,000.00](docs/images/bank-note.png)

## Features

**For players**
- `/pay` works for offline players too, and they hear about it when they come back
- `/baltop` shows the richest players with their heads
- **Bank notes:** `/withdraw 500` turns money into an item you can trade, store or drop. Right click it to get the money back
- Type amounts the short way: `10k`, `2.5m`

**For admins**
- **Money history:** `/eco history <player>` shows where someone's money came from and went, including which plugin gave or took it
- **Import from EssentialsX** with one command, with a backup first
- Every command has its own permission
- Every message, sound and limit can be changed, with `&a` codes, `&#ff8800` hex colors and MiniMessage

**Built to be safe**
- Money is stored in a real database (SQLite, nothing to set up) and saved right after every change
- A payment is saved for both players or for neither, even if the server crashes
- Money is counted in whole cents, so there are no rounding errors
- A copied bank note only pays once
- Big payments have to be typed twice

## Requirements

- Paper 1.21.11 or newer
- [Vault](https://www.spigotmc.org/resources/vault.34315/)

## Installation

1. Download [`SimpleEconomy-1.0.0.jar`](SimpleEconomy-1.0.0.jar?raw=true) and put it in the `plugins` folder, together with Vault.
2. Restart the server.

### Coming from EssentialsX?

1. Run `/eco import essentials`. It shows what it found and doesn't change anything yet.
2. Run `/eco import essentials confirm` to copy everyone's money.

You can keep EssentialsX for its other features. Plugins that use Vault, and commands like `/pay` and `/balance`, will use SimpleEconomy. Only things inside EssentialsX itself, like its signs and command costs, keep using its old money.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/balance` | Shows your money | `simpleeconomy.balance` |
| `/balance <player>` | Shows someone else's money | `simpleeconomy.balance.others` |
| `/pay <player> <amount>` | Sends money | `simpleeconomy.pay` |
| `/baltop` | Shows the richest players | `simpleeconomy.baltop` |
| `/withdraw <amount>` | Makes a bank note | `simpleeconomy.withdraw` |
| `/eco give <player> <amount>` | Gives money | `simpleeconomy.eco.give` |
| `/eco take <player> <amount>` | Takes money | `simpleeconomy.eco.take` |
| `/eco set <player> <amount>` | Sets someone's money | `simpleeconomy.eco.set` |
| `/eco reset <player>` | Back to the starting balance | `simpleeconomy.eco.reset` |
| `/eco history [player]` | Shows where money came from and went | `simpleeconomy.eco.history` |
| `/eco import essentials` | Copies balances from EssentialsX | `simpleeconomy.eco.import` |
| `/eco reload` | Reloads the files | `simpleeconomy.eco.reload` |

Cashing in a bank note needs `simpleeconomy.deposit`. Everyone has the player permissions by default, and operators have the `/eco` ones. `simpleeconomy.admin` gives all of `/eco` at once.

## Configuration

```yaml
starting-balance: 100
max-balance: 1000000000000
currency-format: "$#,##0.00"   # or "#,##0.## coins"
decimals: 2                    # 0 if your money has no cents

pay:
  minimum: 1
  confirm-from: 10000          # bigger payments have to be typed twice

bank-notes:
  enabled: true
  minimum: 1
  item: PAPER

baltop:
  hidden: []                   # players that should not be listed

history:
  enabled: true
  keep-days: 0                 # 0 keeps everything
```

All texts are in `messages.yml`. Balances are in `money.db`, so include that file in your backups.

## License

Free to use on any server, including ones that make money. Please don't resell it or upload it somewhere else. See [LICENSE](LICENSE).
