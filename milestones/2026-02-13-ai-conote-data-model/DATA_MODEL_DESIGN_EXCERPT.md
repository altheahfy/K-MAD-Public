# AI CoNote 設計書（パラグラフライティング版）

> 当時の保存資料の公開用複製。編集 2026-12-23。省略・参照先変更は本文と[来歴](PROVENANCE.md)を参照。


［公開範囲外の箇所を省略］

### 5.2 Atom（最小単位）

```typescript
Atom {
  atom_id: string;              // 不変ID
  sentence: string;             // センテンス本文
  
  // 永続的アイデンティティ
  topic_tags: string[];         // 話題タグ（例：["AI", "キャッシュ", "戦略"]）
  
  // 非永続（Structure側で付与）
  // role_tags は含まない → Structure.role_mapで管理
}
```

**重要な設計原則:**
- Atomは「意味の最小単位」
- **話題的アイデンティティは持つ**（topic_tags）
- **論理的役割アイデンティティは持たない**（role_tagsなし）
- 別のStructureに持っていけば役割が変わる（可逆性）

**例:**
```json
{
  "atom_id": "atom_001",
  "sentence": "現行DBのレスポンスが遅い",
  "topic_tags": ["DB", "性能", "問題"]
}
```

### 5.3 Edge（ボンド：論理関係）

```typescript
Edge {
  edge_id: string;
  from: atom_id;                // 始点Atom
  to: atom_id;                  // 終点Atom
  relation: "and" | "but" | "so";  // 関係タイプ
  sub_relation: string;         // 詳細（例："especially", "despite", "therefore"）
  directed: boolean;            // 有向性（デフォルト: false）
}
```

**Edgeタイプ詳細:**

#### ① ANDタイプ（並列）
話を前へ直線的に進めるために、別種の要素を追加

- `and`: 相関関係が薄いものを並べる
- `also, as well as`: 同種の要素を追加
- `especially, above all`: 強調したい要素
- `before, after`: 順序付け（directed=true）
- `for example, such as`: 例示
- `in summary`: 要約

#### ② BUTタイプ（対比）
流れが変わることを予告

- `whereas, by comparison`: 因果関係なしのコントラスト
- `except, yet, despite`: 因果関係ありのコントラスト
- `providing that`: 条件提示

#### ③ SOタイプ（因果）
先行要素が「原因・目的・条件」、後続要素が「結果」

- `due to, for this reason`: 原因（directed=true）
- `in order to, so that`: 目的（directed=true）
- `in that case, as long as`: 条件（directed=true）
- `so, as a result`: 結果（directed=true）

**例:**
```json
{
  "edge_id": "edge_001",
  "from": "atom_001",
  "to": "atom_002",
  "relation": "so",
  "sub_relation": "therefore",
  "directed": true
}
```

### 5.4 Structure（パラグラフ）

```typescript
Structure {
  structure_id: string;
  type: "TitleTopic" | "Supporting" | "Concluding";
  parent: composition_id | structure_id;  // 親（Composition or SubStructure）
  
  atoms: Atom[];
  edges: Edge[];
  
  // 役割マップ（この構造内でのAtomの役割）
  role_map: {
    [atom_id]: "topic" | "thesis" | "attention" |
               "explanation" | "example" | "conclusion" |
               "restate" | "present"
  };
  
  // サブ構造（Supportingの場合）
  sub_structures?: SubStructure[];
}
```

**SubStructure（S-Topic / S-Explain / S-Link）:**
```typescript
SubStructure {
  structure_id: string;
  type: "S-Topic" | "S-Explain" | "S-Link";
  parent: structure_id;  // 親Structure
  
  atoms: Atom[];
  edges: Edge[];
  
  role_map: {
    [atom_id]: string;
  };
}
```

**パラグラフ形式:**

| 形式 | 用途 | 構成 |
|------|------|------|
| **TTA** | Title Topic | Topic + Thesis + Attention |
| **TEEL** | Supporting | Topic + Explain + Example + Link |
| **RECAP** | Concluding | Restate + Explain + Close + Avoid + Present |


［公開範囲外の箇所を省略］
