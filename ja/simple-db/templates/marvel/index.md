---
url: https://simpleasyty.com/ja/simple-db/templates/marvel/
language: ja
---

Simple DB

# Marvel サンプル — Simple DB

ヒーロー、チーム、所属、能力のデータで SQL の結合と集計を練習します。

アプリ内の名前: `Marvel sample` · テンプレートのバージョン: 2.4.1

## 対象チーム

リレーショナルデータモデルを学ぶチーム

## 解決する業務上の課題

一人のヒーローが複数のチームに所属し、複数の能力を持つ場合を表現します。別々のテーブルにすることで、ヒーローの重複登録を避けて関係を検索できます。

## できること

- 多対多の所属モデルを確認できます。

- ヒーローやチームの集計クエリを確認できます。

- 業務データを使う前に架空のレコードで試せます。

## 含まれるテーブルとデータモデル

- `heroes`

- `teams`

- `hero_teams`

- `powers`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `hero_teams``heroes`

- `hero_teams``teams`

- `powers``heroes`

**テーブル定義** 

```sql
CREATE TABLE heroes (
  id INT NOT NULL AUTO_INCREMENT,
  alias VARCHAR(128) NOT NULL,
  civilian_name VARCHAR(128) NULL,
  city VARCHAR(128) NULL,
  alignment VARCHAR(32) NOT NULL DEFAULT 'hero',
  power_level INT NOT NULL DEFAULT 50,
  hp INT NOT NULL DEFAULT 100,
  attack INT NOT NULL DEFAULT 40,
  defense INT NOT NULL DEFAULT 40,
  tier VARCHAR(32) NOT NULL DEFAULT 'street',
  PRIMARY KEY (id),
  UNIQUE KEY uq_heroes_alias (alias),
  KEY idx_heroes_alignment (alignment)
)
```

```sql
CREATE TABLE teams (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(128) NOT NULL,
  base_city VARCHAR(128) NULL,
  founded_year INT NULL,
  threat_response_score INT NOT NULL DEFAULT 50,
  PRIMARY KEY (id),
  UNIQUE KEY uq_teams_name (name)
)
```

```sql
CREATE TABLE hero_teams (
  id INT NOT NULL AUTO_INCREMENT,
  hero_id INT NOT NULL,
  team_id INT NOT NULL,
  is_leader TINYINT(1) NOT NULL DEFAULT 0,
  joined_year INT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_hero_team (hero_id, team_id),
  KEY idx_ht_team (team_id)
)
```

```sql
CREATE TABLE powers (
  id INT NOT NULL AUTO_INCREMENT,
  hero_id INT NOT NULL,
  name VARCHAR(128) NOT NULL,
  power_type VARCHAR(64) NULL,
  power_rank INT NOT NULL DEFAULT 5,
  PRIMARY KEY (id),
  KEY idx_powers_hero (hero_id)
)
```

```sql
CREATE VIEW team_roster AS
SELECT t.name AS team_name, h.alias, h.civilian_name, h.city, h.alignment, h.tier, h.power_level, ht.is_leader
FROM hero_teams ht
JOIN teams t ON t.id = ht.team_id
JOIN heroes h ON h.id = ht.hero_id
```

```sql
CREATE VIEW powers_by_hero AS
SELECT h.alias, h.civilian_name, p.name AS power_name, p.power_type, p.power_rank
FROM heroes h
LEFT JOIN powers p ON p.hero_id = h.id
```

```sql
CREATE VIEW team_power_rankings AS
SELECT
  t.name AS team_name,
  COALESCE(SUM(h.power_level), 0) AS total_power,
  COUNT(h.id) AS members,
  t.threat_response_score
FROM teams t
LEFT JOIN hero_teams ht ON ht.team_id = t.id
LEFT JOIN heroes h ON h.id = ht.hero_id
GROUP BY t.id, t.name, t.threat_response_score
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `team_roster` · SQL ビュー

結果の表示: カード

- `powers_by_hero` · SQL ビュー

結果の表示: カード, テーブル

- `team_power_rankings` · SQL ビュー

結果の表示: 指標, チャート

- `hero_combat_stats` · 保存済みクエリ

結果の表示: 指標, チャート

- `power_by_alignment` · 保存済みクエリ

結果の表示: 指標, チャート

- `powers_taxonomy_counts` · 保存済みクエリ

結果の表示: 指標, チャート

- `heroes_in_city` · 保存済みクエリ

結果の表示: カード

- `team_roster_filtered` · 保存済みクエリ

結果の表示: カード

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `hero_combat_stats`

```sql
SELECT alias, power_level, hp, attack, defense, alignment
FROM heroes
ORDER BY power_level DESC, alias
LIMIT 15
```

### `power_by_alignment`

```sql
SELECT
  alignment,
  SUM(power_level) AS total_power,
  COUNT(*) AS heroes
FROM heroes
GROUP BY alignment
ORDER BY total_power DESC
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO heroes (id, alias, civilian_name, city, alignment, power_level, hp, attack, defense, tier) VALUES
  (1, 'Spider-Man', 'Peter Parker', 'New York', 'hero', 78, 160, 70, 65, 'hero'),
  (2, 'Iron Man', 'Tony Stark', 'New York', 'hero', 90, 180, 88, 85, 'elite'),
  (3, 'Captain America', 'Steve Rogers', 'New York', 'hero', 80, 190, 76, 82, 'hero'),
  (4, 'Black Widow', 'Natasha Romanoff', 'New York', 'hero', 68, 130, 64, 55, 'street'),
  (5, 'Thor', 'Thor Odinson', 'Asgard', 'hero', 97, 320, 96, 90, 'cosmic'),
  (6, 'Hulk', 'Bruce Banner', 'New York', 'hero', 95, 400, 98, 88, 'elite'),
  (7, 'Wolverine', 'Logan', 'Canada', 'antihero', 80, 260, 82, 70, 'hero'),
  (8, 'Storm', 'Ororo Munroe', 'New York', 'hero', 88, 190, 84, 72, 'elite'),
  (9, 'Loki', 'Loki Laufeyson', 'Asgard', 'antihero', 82, 170, 70, 68, 'elite'),
  (10, 'Mister Fantastic', 'Reed Richards', 'New York', 'hero', 85, 150, 66, 70, 'elite'),
  (11, 'Invisible Woman', 'Sue Storm', 'New York', 'hero', 83, 140, 60, 92, 'elite'),
  (12, 'Human Torch', 'Johnny Storm', 'New York', 'hero', 79, 135, 82, 55, 'hero'),
  (13, 'The Thing', 'Ben Grimm', 'New York', 'hero', 86, 380, 84, 94, 'elite'),
  (14, 'Silver Surfer', 'Norrin Radd', 'Space', 'antihero', 98, 450, 97, 95, 'cosmic'),
  (15, 'Galactus', NULL, 'Space', 'villain', 100, 999, 100, 99, 'cosmic'),
  (16, 'Doctor Strange', 'Stephen Strange', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (17, 'Scarlet Witch', 'Wanda Maximoff', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (18, 'Vision', NULL, 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (19, 'Falcon', 'Sam Wilson', 'Washington', 'hero', 50, 100, 40, 40, 'street'),
  (20, 'Winter Soldier', 'Bucky Barnes', 'Brooklyn', 'antihero', 50, 100, 40, 40, 'street'),
  (21, 'Ant-Man', 'Scott Lang', 'San Francisco', 'hero', 50, 100, 40, 40, 'street'),
  (22, 'Wasp', 'Hope van Dyne', 'San Francisco', 'hero', 50, 100, 40, 40, 'street'),
  (23, 'Captain Marvel', 'Carol Danvers', 'Louisiana', 'hero', 50, 100, 40, 40, 'street'),
  (24, 'Black Panther', 'T''Challa', 'Wakanda', 'hero', 50, 100, 40, 40, 'street'),
  (25, 'Shuri', 'Shuri', 'Wakanda', 'hero', 50, 100, 40, 40, 'street'),
  (26, 'Okoye', 'Okoye', 'Wakanda', 'hero', 50, 100, 40, 40, 'street'),
  (27, 'Doctor Doom', 'Victor von Doom', 'Latveria', 'villain', 50, 100, 40, 40, 'street'),
  (28, 'Magneto', 'Erik Lehnsherr', 'Genosha', 'antihero', 50, 100, 40, 40, 'street'),
  (29, 'Professor X', 'Charles Xavier', 'Westchester', 'hero', 50, 100, 40, 40, 'street'),
  (30, 'Jean Grey', 'Jean Grey', 'Westchester', 'hero', 50, 100, 40, 40, 'street'),
  (31, 'Cyclops', 'Scott Summers', 'Westchester', 'hero', 50, 100, 40, 40, 'street'),
  (32, 'Beast', 'Hank McCoy', 'Westchester', 'hero', 50, 100, 40, 40, 'street'),
  (33, 'Rogue', 'Anna Marie', 'Mississippi', 'hero', 50, 100, 40, 40, 'street'),
  (34, 'Gambit', 'Remy LeBeau', 'New Orleans', 'antihero', 50, 100, 40, 40, 'street'),
  (35, 'Nightcrawler', 'Kurt Wagner', 'Germany', 'hero', 50, 100, 40, 40, 'street'),
  (36, 'Colossus', 'Piotr Rasputin', 'Russia', 'hero', 50, 100, 40, 40, 'street'),
  (37, 'Kitty Pryde', 'Katherine Pryde', 'Illinois', 'hero', 50, 100, 40, 40, 'street'),
  (38, 'Iceman', 'Bobby Drake', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (39, 'Angel', 'Warren Worthington', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (40, 'Psylocke', 'Betsy Braddock', 'London', 'hero', 50, 100, 40, 40, 'street'),
  (41, 'Deadpool', 'Wade Wilson', 'Canada', 'antihero', 50, 100, 40, 40, 'street'),
  (42, 'Cable', 'Nathan Summers', 'Future', 'antihero', 50, 100, 40, 40, 'street'),
  (43, 'Domino', 'Neena Thurman', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (44, 'Elektra', 'Elektra Natchios', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (45, 'Daredevil', 'Matt Murdock', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (46, 'Punisher', 'Frank Castle', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (47, 'Jessica Jones', 'Jessica Jones', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (48, 'Luke Cage', 'Luke Cage', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (49, 'Iron Fist', 'Danny Rand', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (50, 'Moon Knight', 'Marc Spector', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (51, 'She-Hulk', 'Jennifer Walters', 'Los Angeles', 'hero', 50, 100, 40, 40, 'street'),
  (52, 'Ms. Marvel', 'Kamala Khan', 'Jersey City', 'hero', 50, 100, 40, 40, 'street'),
  (53, 'Spider-Gwen', 'Gwen Stacy', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (54, 'Miles Morales', 'Miles Morales', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (55, 'Venom', 'Eddie Brock', 'New York', 'antihero', 50, 100, 40, 40, 'street'),
  (56, 'Carnage', 'Cletus Kasady', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (57, 'Green Goblin', 'Norman Osborn', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (58, 'Doctor Octopus', 'Otto Octavius', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (59, 'Kingpin', 'Wilson Fisk', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (60, 'Mysterio', 'Quentin Beck', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (61, 'Sandman', 'Flint Marko', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (62, 'Electro', 'Max Dillon', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (63, 'Vulture', 'Adrian Toomes', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (64, 'Thanos', NULL, 'Titan', 'villain', 50, 100, 40, 40, 'street'),
  (65, 'Ultron', NULL, 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (66, 'Loki Agent', 'Sylvie', 'Asgard', 'antihero', 50, 100, 40, 40, 'street'),
  (67, 'Heimdall', 'Heimdall', 'Asgard', 'hero', 50, 100, 40, 40, 'street'),
  (68, 'Valkyrie', 'Brunnhilde', 'Asgard', 'hero', 50, 100, 40, 40, 'street'),
  (69, 'Rocket', 'Rocket', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (70, 'Groot', 'Groot', 'Knowhere', 'hero', 50, 100, 40, 40, 'street'),
  (71, 'Star-Lord', 'Peter Quill', 'Missouri', 'antihero', 50, 100, 40, 40, 'street'),
  (72, 'Gamora', 'Gamora', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (73, 'Drax', 'Drax', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (74, 'Mantis', 'Mantis', 'Knowhere', 'hero', 50, 100, 40, 40, 'street'),
  (75, 'Nebula', 'Nebula', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (76, 'Yondu', 'Yondu Udonta', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (77, 'Nick Fury', 'Nick Fury', 'Washington', 'hero', 50, 100, 40, 40, 'street'),
  (78, 'Maria Hill', 'Maria Hill', 'Washington', 'hero', 50, 100, 40, 40, 'street'),
  (79, 'Phil Coulson', 'Phil Coulson', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (80, 'Hawkeye', 'Clint Barton', 'Iowa', 'hero', 50, 100, 40, 40, 'street'),
  (81, 'Kate Bishop', 'Kate Bishop', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (82, 'Yelena Belova', 'Yelena Belova', 'Russia', 'antihero', 50, 100, 40, 40, 'street'),
  (83, 'Red Guardian', 'Alexei Shostakov', 'Russia', 'antihero', 50, 100, 40, 40, 'street'),
  (84, 'Taskmaster', 'Tony Masters', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (85, 'Crossbones', 'Brock Rumlow', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (86, 'Baron Zemo', 'Helmut Zemo', 'Sokovia', 'villain', 50, 100, 40, 40, 'street'),
  (87, 'Killmonger', 'N''Jadaka', 'Wakanda', 'villain', 50, 100, 40, 40, 'street'),
  (88, 'M''Baku', 'M''Baku', 'Wakanda', 'antihero', 50, 100, 40, 40, 'street'),
  (89, 'Wong', 'Wong', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (90, 'America Chavez', 'America Chavez', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (91, 'Shang-Chi', 'Shang-Chi', 'San Francisco', 'hero', 50, 100, 40, 40, 'street'),
  (92, 'Katy Chen', 'Katy Chen', 'San Francisco', 'hero', 50, 100, 40, 40, 'street'),
  (93, 'Abomination', 'Emil Blonsky', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (94, 'Leader', 'Samuel Sterns', 'New York', 'villain', 50, 100, 40, 40, 'street'),
  (95, 'Red Hulk', 'Thaddeus Ross', 'Washington', 'antihero', 50, 100, 40, 40, 'street'),
  (96, 'Betty Ross', 'Betty Ross', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (97, 'Adam Warlock', 'Adam Warlock', 'Knowhere', 'hero', 50, 100, 40, 40, 'street'),
  (98, 'Cosmo', 'Cosmo', 'Knowhere', 'hero', 50, 100, 40, 40, 'street'),
  (99, 'Kraglin', 'Kraglin Obfonteri', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (100, 'Nova', 'Richard Rider', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (101, 'Quicksilver', 'Pietro Maximoff', 'Sokovia', 'hero', 50, 100, 40, 40, 'street'),
  (102, 'War Machine', 'James Rhodes', 'Washington', 'hero', 50, 100, 40, 40, 'street'),
  (103, 'Rescue', 'Pepper Potts', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (104, 'Happy Hogan', 'Happy Hogan', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (105, 'Jane Foster', 'Jane Foster', 'New York', 'hero', 50, 100, 40, 40, 'street'),
  (106, 'Darcy Lewis', 'Darcy Lewis', 'New Mexico', 'hero', 50, 100, 40, 40, 'street'),
  (107, 'Sif', 'Sif', 'Asgard', 'hero', 50, 100, 40, 40, 'street'),
  (108, 'Hela', 'Hela', 'Asgard', 'villain', 50, 100, 40, 40, 'street'),
  (109, 'Surtur', NULL, 'Muspelheim', 'villain', 50, 100, 40, 40, 'street'),
  (110, 'Ego', NULL, 'Space', 'villain', 50, 100, 40, 40, 'street'),
  (111, 'Ronan', 'Ronan', 'Hala', 'villain', 50, 100, 40, 40, 'street'),
  (112, 'Korath', 'Korath', 'Hala', 'villain', 50, 100, 40, 40, 'street'),
  (113, 'Collector', 'Taneleer Tivan', 'Knowhere', 'antihero', 50, 100, 40, 40, 'street'),
  (114, 'Grandmaster', NULL, 'Sakaar', 'antihero', 50, 100, 40, 40, 'street'),
  (115, 'Korg', 'Korg', 'Sakaar', 'hero', 50, 100, 40, 40, 'street')
```

## このテンプレートのインストール

- Confluence Cloud 管理者に、Marketplace から Simple DB をインストールしてもらいます。

- Apps → Simple DB → Templates を開き、元のカタログ名でテンプレートを探して、含まれるオブジェクトを確認します。

- Install を選び、プロジェクト、名前の接頭辞、サンプルデータの選択を確認して実行します。インストール後は Studio でオブジェクトを開きます。

- サンプルレコードとクエリを業務に合わせて変更します。更新や置き換えの前に影響を確認し、必要なデータを保全してください。

## 保存とアクセス

リレーショナルデータは Atlassian Forge SQL、補助的な設定は Forge KVS を使用します。アクセスにはアプリ、オブジェクト、ページの権限が関係します。Confluence と Jira のインストールは別々のデータベースを持ちます。業務データを入れる前に、保存、保持、アクセスの説明を確認してください。

## 関連ドキュメント

- [テンプレートを使う](https://simpleasyty.com/ja/simple-db/docs/templates/)

- [名前付き SQL パラメーターを使う](https://simpleasyty.com/ja/simple-db/docs/sql-parameters/)

- [アクセスと共有](https://simpleasyty.com/ja/simple-db/docs/access/)

- [データ所在地](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [Forge での保存](https://simpleasyty.com/ja/simple-db/docs/forge-storage/)

## Simple DB

[Atlassian Marketplace で見る](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Marketplace のレビューを読む・書く](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

すべての利用者からのフィードバックを歓迎します。レビューは任意で、サポートや報酬とは関係ありません。

[サポートへの連絡・フィードバック](https://simpleasyty.com/ja/support/)
