---
url: https://simpleasyty.com/ja/simple-db/templates/star-wars/
language: ja
---

Simple DB

# Star Wars サンプル — Simple DB

惑星、登場人物、映画、出演関係のテーブルでリレーショナル SQL を学びます。

アプリ内の名前: `Star Wars sample` · テンプレートのバージョン: 2.4.1

## 対象チーム

結合とクエリ結果表示を学ぶチーム

## 解決する業務上の課題

なじみのある架空のデータを使うと、一対多や多対多の関係を理解しやすくなります。学んだ SQL の方法を、その後で業務データに応用できます。

## できること

- 登場人物と出身惑星を結合できます。

- 映画と登場人物の関係を確認できます。

- ランキングや集計のクエリを試せます。

## 含まれるテーブルとデータモデル

- `planets`

- `characters`

- `films`

- `film_characters`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `characters``planets`

- `film_characters``films`

- `film_characters``characters`

**テーブル定義** 

```sql
CREATE TABLE planets (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(128) NOT NULL,
  climate VARCHAR(64) NULL,
  terrain VARCHAR(128) NULL,
  population BIGINT NULL,
  strategic_value INT NOT NULL DEFAULT 50,
  PRIMARY KEY (id),
  UNIQUE KEY uq_planets_name (name)
)
```

```sql
CREATE TABLE characters (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(128) NOT NULL,
  species VARCHAR(64) NULL,
  affiliation VARCHAR(64) NULL,
  homeworld_id INT NULL,
  power INT NOT NULL DEFAULT 50,
  hp INT NOT NULL DEFAULT 100,
  force_rating INT NOT NULL DEFAULT 0,
  threat_level VARCHAR(32) NOT NULL DEFAULT 'standard',
  PRIMARY KEY (id),
  UNIQUE KEY uq_characters_name (name),
  KEY idx_characters_homeworld (homeworld_id),
  KEY idx_characters_affiliation (affiliation)
)
```

```sql
CREATE TABLE films (
  id INT NOT NULL AUTO_INCREMENT,
  episode INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  release_year INT NULL,
  director VARCHAR(128) NULL,
  rating DECIMAL(3, 1) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_films_episode (episode)
)
```

```sql
CREATE TABLE film_characters (
  id INT NOT NULL AUTO_INCREMENT,
  film_id INT NOT NULL,
  character_id INT NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_film_character (film_id, character_id),
  KEY idx_fc_character (character_id)
)
```

```sql
CREATE VIEW film_cast AS
SELECT f.episode AS episode, f.title AS film, c.name AS character_name, c.species, c.power, c.force_rating, p.name AS homeworld
FROM film_characters fc
JOIN films f ON f.id = fc.film_id
JOIN characters c ON c.id = fc.character_id
LEFT JOIN planets p ON p.id = c.homeworld_id
```

```sql
CREATE VIEW characters_by_planet AS
SELECT p.name AS planet, p.climate, p.strategic_value, c.name AS character_name, c.affiliation, c.power
FROM planets p
LEFT JOIN characters c ON c.homeworld_id = p.id
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `film_cast` · SQL ビュー

結果の表示: カード, テーブル

- `characters_by_planet` · SQL ビュー

結果の表示: カード

- `character_power_leaderboard` · 保存済みクエリ

結果の表示: 指標, チャート

- `force_by_affiliation` · 保存済みクエリ

結果の表示: 指標, チャート

- `population_by_planet` · 保存済みクエリ

結果の表示: 指標, チャート

- `film_by_episode` · 保存済みクエリ

結果の表示: カード

- `characters_by_affiliation` · 保存済みクエリ

結果の表示: カード

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `character_power_leaderboard`

```sql
SELECT name, power, hp, force_rating, affiliation
FROM characters
ORDER BY power DESC, name
LIMIT 12
```

### `force_by_affiliation`

```sql
SELECT
  affiliation,
  SUM(force_rating) AS total_force,
  COUNT(*) AS members
FROM characters
WHERE affiliation IS NOT NULL
GROUP BY affiliation
HAVING SUM(force_rating) > 0
ORDER BY total_force DESC
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO planets (id, name, climate, terrain, population, strategic_value) VALUES
  (1, 'Tatooine', 'arid', 'desert', 200000, 55),
  (2, 'Alderaan', 'temperate', 'grasslands, mountains', 2000000000, 92),
  (3, 'Naboo', 'temperate', 'grassy hills, swamps', 4500000000, 85),
  (4, 'Corellia', 'temperate', 'plains, urban', 3000000000, 78),
  (5, 'Kashyyyk', 'tropical', 'forests, jungles', 45000000, 70),
  (6, 'Endor', 'temperate', 'forest moon', 30000000, 65),
  (7, 'Hoth', 'frozen', 'ice plains, caves', 300, 60),
  (8, 'Bespin', 'temperate', 'gas giant, cloud city', 6000000, 74)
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
