This page lists the terms used in the English translation of WOLF RPG Editor.

## General

| Japanese | English | Note |
| :- | :- | :- |
| 基本システム | Base System | The core RPG system included by default. |
| ゲームの基本設定 | Basic Game Settings | Also known simply as "Game Settings." |
| 文字コード | Character Encoding | Such as UTF-8 and Shift-JIS. |
| 決定キー | Confirm Key | A key or button used to confirm selections in menus or advance messages. |
| 復号 | Decryption | The opposite of encryption, not decoding. |
| POV十字キー | Directional Pad | The directional buttons on a gamepad. Follows Xbox terminology. Also known as "D-pad." |
| 空データ | Empty Data | A minimal project that can be created in the editor. |
| 周波数 | Pitch | A sound option. |
| テストプレイ | Playtest | A feature that runs the game from the editor and provides debugging features. |
| 顔グラフィック | Portrait | A character image displayed in the message window. |
| ゲーム画面サイズ | Screen Resolution | A game setting. |
| 拡大率 | Scale | How much something is enlarged or reduced. |
| X座標 | X Position | The horizontal position of something. |
| Y座標 | Y Position | The vertical position of something. |

## Database and variables

| Japanese | English | Note |
| :- | :- | :- |
| ユーザーデータベース | User Database | A database for data that normally doesn't change during gameplay. |
| 可変データベース | Variable Database | A database for data that can be changed during gameplay. |
| システムデータベース | System Database | A database containing map settings, normal variables, and system settings. |
| タイプ | Type | A database category containing entries with the same structure. |
| データ | Data | An individual database entry within a Type. |
| 項目 | Field | A property that makes up each Data entry. |
| タイプ設定 | Type Definition | Settings for a Type in a database. Matches the wording of the "Define" button. |
| Y列 | Y Row | The Field number of an XY-Array. |
| 数値変数 | Numeric Variable | A variable that can only store numbers. |
| 文字列変数 | String Variable | A variable that stores text. |
| 通常変数 | Normal Variable | A variable that can be used everywhere. |
| 予備変数 | Spare Variable | A variable that can be used everywhere. |
| システム変数 | System Variable | A numbered variable used for built-in game settings and information. |
| システム文字列 | System String | A numbered string used for built-in game settings and information. |
| セルフ変数 | Self Variable | A variable belonging to a Map Event or Common Event. |
| 変数呼び出し値 | Variable Reference Value | A value of 1,000,000 or greater used to refer to a variable while the game is running. |

## Map and characters

| Japanese | English | Note |
| :- | :- | :- |
| オートタイル | Auto-Tile | A map tile with multiple patterns that can connect automatically when placed or animate during gameplay. |
| 基本タイルセット | Base Tileset | A base image containing multiple tiles. Auto-tiles are added to it. |
| 基本タイル | Base Tile | A map tile within a base tileset. |
| 透明チップ | Blank Tile | The top-left tile (tile 0) of a tileset. |
| マップチップ | Map Tile | |
| 通行設定 | Tile Settings | Passability and other attributes of tiles or tilesets. The Japanese terms are used inconsistently. |
| タイル設定 | Tileset Settings | Passability and other attributes of tiles or tilesets. |
| すり抜け | Pass-Through | An option that allows a character to pass through impassable tiles. |
| 精密座標 | Precise Position | A position measured in 0.5-unit steps. |
| 主人公 | Leader | The first character in the party, who is also the player character. |
| 仲間 | Follower | A party member other than the first character. |
| キャラチップ | Character Sprite | An image containing walking and idle animation frames for a character. |
| 移動アニメ | Walk Animation | The animation played when a character moves. |
| 前面表示 | Above Characters | An option to display a character above other characters. Appears in the Map Event Editor, Move Route, and more. |

## Events and commands

| Japanese | English | Note |
| :- | :- | :- |
| マップイベント | Map Event | An event placed on a map. |
| コモンイベント | Common Event | An event that is not tied to a specific map and can be used throughout the game. Also known simply as "Common." |
| 起動条件 | Trigger | A setting that determines when a Map or Common Event runs. |
| 自動実行 | Autorun | A trigger type. |
| 並列実行 | Parallel Process | A trigger type. |
| イベントコマンド | Event Command | A command used in Map and Common Events. |
| コマンド文 | Command Text | The text displayed for commands in the Map and Common Event windows. |
| コマンド挿入ウィンドウ | Command Window | A window for inserting commands into Map and Common Events. |
| 条件分岐 | Condition | Refers to the Condition (Number) and Condition (String) commands. |
| 分岐 | Case | One of the branches in a Condition (Number) or Condition (String) command. |
| ピクチャ番号 | Picture ID | An identifier assigned to each picture. |
| 文字列ピクチャ | String Picture | A picture that displays text. |
| 表示形式 | Blend Mode | An option for the Picture command. |
| 自由変形 | Free Transform | An option for the Picture command. |
| ピクセル補正値 | Pixel Offset | The amount shifted in pixels by the Pixel Movement effect. |
| 処理時間 | Duration | An option for commands such as Picture or Effect. |
| 特殊文字 | Special Character | A code used in text to insert variable values or change how text is displayed. |
| 動作指定 | Move Route | A sequence of commands that controls character movement and behavior. |

## Event command names

| Japanese | English |
| :- | :- |
| 文章の表示 | Show Message |
| 選択肢 | Show Choices |
| 変数操作 | Set Variable |
| DB操作 | DB Management |
| 文字列操作 | Set String |
| 変数操作+ | Set Variable+ |
| 条件(数値) | Condition (Number) |
| 条件(文字列) | Condition (String) |
| キー入力 | Key Input |
| ピクチャ | Picture |
| エフェクト | Effect |
| サウンド | Sound |
| ｾｰﾌﾞ・ﾛｰﾄﾞ操作 | Save/Load |
| パーティ画像 | Party Sprites |
| チップ処理 | Tile Management |
| 場所移動 | Transfer |
| イベント制御 | Event Control |
| コモンイベント | Common Event |
| ダウンロード | Download |
| プロ版機能 | Pro Features |
