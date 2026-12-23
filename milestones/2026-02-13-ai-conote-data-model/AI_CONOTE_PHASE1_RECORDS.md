# AI_CoNote データモデル実装の記録

> 2026年2月13日の非公開Git版からの抜粋。Phase 1は同日の進捗記録。モデルの宣言は同日コミットの3ファイルと照合した。版・日時は[来歴](PROVENANCE.md)を参照。

## Phase 1: データモデル実装 ✅ 完了（2026年2月13日）

### 目標
パラグラフライティングのための階層的データモデルを実装し、基本動作を確認する

### 実装内容

#### 1. データモデル（5モデル）
- ✅ Atom［非公開参照先省略］ - 最小意味単位（センテンス）
  - `sentence: str` - 本文
  - `topic_tags: List[str]` - 話題タグ
  - `get_display_text()` - 表示用テキスト
  
- ✅ Edge［非公開参照先省略］ - Atom間の論理関係
  - `relation: EdgeRelation` - "and" / "but" / "so"
  - `sub_relation: str` - 詳細関係（"therefore", "whereas"等）
  - `EDGE_SUB_RELATIONS` - 詳細関係辞書
  - `get_visual_notation()` - 視覚記号（"...", "⇔", "⇒"）
  
- ✅ Structure［非公開参照先省略］ - Atomの集まり（T/E/E/L要素）
  - `name: str` - "Topic", "Explanation", "Example", "Link"等
  - `atoms: List[Atom]` - 含まれるAtom群
  - `edges: List[Edge]` - 含まれるEdge群
  - `role_map: Dict[str, str]` - Atomの役割マップ
  - 標準名定義: `TEEL_STRUCTURE_NAMES`, `TTA_STRUCTURE_NAMES`, `RECAP_STRUCTURE_NAMES`
  
- ✅ Composition［非公開参照先省略］ - Structureの集まり
  - `type: CompositionType` - "TitleTopic" / "Supporting" / "Concluding"
  - `structures: List[Structure]` - Structure群
  - **⭐ Structure自動ソート機能**
    - TitleTopic: TTA順序（Topic, Thesis, Attention）
    - Supporting: TEEL順序（Topic, Explanation, Example, Link）
    - Concluding: RECAP順序（Restate, Explain, Close, Present）
  
- ✅ Document［非公開参照先省略］ - Compositionの集まり
  - `compositions: List[Composition]` - Composition群
  - `validate_composition_structure()` - 構造検証
  - **⭐ Composition自動ソート機能**
    - 常に TitleTopic → Supporting → Concluding の順序

#### 2. 正しい階層構造の確立 ⚠️ 重要な修正

**初期実装（誤り）**:
```
Atom → Structure(TitleTopic/Supporting) → Composition(Essay) → Document
```

**修正後（正しい）**:
```
Level 1: Atom（センテンス）
  ↓ 集まる
Level 2: Structure（Topic/Explanation/Example/Link等の要素）
  ↓ 集まる
Level 3: Composition（TitleTopic/Supporting/Concluding）
  ↓ 集まる
Level 4: Document
```

**修正理由**: ユーザーの手動テストにより、階層の逆転が発見された
- 修正日時: 2026年2月13日
- 対象ファイル: structure.py, composition.py, document.py（完全書き直し）
- バックアップ: structure_old.py, composition_old.py

#### 3. デモUI作成
- ✅ Streamlit UI［非公開参照先省略］ - インタラクティブな動作確認UI
  - 6ページ構成
    1. サンプルデータ生成
    2. Atom作成
    3. Edge作成
    4. Structure作成
    5. Composition作成
    6. Document構築・表示
  - リアルタイムプレビュー
  - JSON出力機能
  - Frozen化機能

#### 4. テスト
- ✅ test_paragraph_models_fixed.py［非公開参照先省略］
  - 全テスト成功
  - 階層構造検証
  - シリアライゼーション検証

#### 5. 自動ソート機能 ⭐ 追加機能
- **Composition順序の自動ソート**
  - `Document.add_composition()` で自動的に TitleTopic → Supporting → Concluding
  - `Document.create()` でも初期化時にソート
  
- **Structure順序の自動ソート**
  - `Composition.add_structure()` でタイプに応じた順序に自動ソート
  - 標準名（TEEL/TTA/RECAP）は正しい順序、カスタム名は後方に配置

### 成果物
| ファイル | 行数 | 説明 |
|---------|------|------|
| atom.py［非公開参照先省略］ | 179 | Atomモデル |
| edge.py［非公開参照先省略］ | 244 | Edgeモデル |
| structure.py［非公開参照先省略］ | 157 | Structureモデル（修正版） |
| composition.py［非公開参照先省略］ | 230 | Compositionモデル（修正版） |
| document.py［非公開参照先省略］ | 312 | Documentモデル（修正版） |
| demo_paragraph_app.py［非公開参照先省略］ | 606 | StreamlitデモUI（修正版） |
| test_paragraph_models_fixed.py［非公開参照先省略］ | 239 | テストスイート |

### 学んだこと
1. **手動テストの重要性**: 自動テストは通っていたが、階層構造が逆転していた → ユーザーの目視で発見
2. **ドメイン知識の必要性**: パラグラフライティングの構造理解が不可欠
3. **設計書の価値**: ideas_memo02.md［非公開参照先省略］の16日間の思考整理があったからこそ実装が可能

### 所要時間
- 初回実装: 約2時間
- 階層修正: 約1時間
- 自動ソート追加: 約30分
- **合計: 約3.5時間**

## 当日モデルの原文

### Atom.topic_tags

```python
    topic_tags: List[str] = field(default_factory=list)  # 話題タグ（例：["AI", "キャッシュ", "戦略"]）
```

### Edge.relation

```python
    relation: EdgeRelation  # "and", "but", "so"
```

### Structure.role_map

```python
    role_map: Dict[str, str] = field(default_factory=dict)  # {atom_id: role}
```
