# 例

4 つの原則を示す実践的なコード例です。各例では、LLM がやりがちな失敗と、その正し方を示します。

---

## 1. 実装前に考える

### 例 1: 隠れた前提

**ユーザーの依頼:** "Add a feature to export user data"

**❌ LLM がやりがちなこと（誤った前提）**

```python
def export_users(format='json'):
    """Export all users to a file."""
    users = User.query.all()
    
    if format == 'json':
        with open('users.json', 'w') as f:
            json.dump([u.to_dict() for u in users], f)
    elif format == 'csv':
        with open('users.csv', 'w') as f:
            writer = csv.DictWriter(f, fieldnames=['id', 'email', 'name'])
            writer.writeheader()
            writer.writerows([u.to_dict() for u in users])
    
    return f"Exported {len(users)} users"
```

**問題点:**
- ALL users を出力すべきだと決めつけている（ページネーションやプライバシーはどうするのか）
- ファイルの保存先を確認せず決めている
- 含めるフィールドを決めつけている
- 実際のデータ構造を確かめず CSV の fieldnames を決めている

**✅ 本来あるべき流れ（前提を表に出す）**

```
Before implementing, I need to clarify:

1. **Scope**: Export all users or filtered subset? (privacy implications)
2. **Format**: You mentioned "export" - did you mean:
   - Download file in browser?
   - Background job with email notification?
   - API endpoint returning data?
3. **Fields**: Which user fields? (some might be sensitive)
4. **Volume**: How many users typically? (affects approach)

Simplest approach: Add an API endpoint that returns paginated JSON.
Would need more info for file-based exports.

What's your preference?
```

### 例 2: 複数の解釈がある

**ユーザーの依頼:** "Make the search faster"

**❌ LLM がやりがちなこと（黙って決める）**

```python
# Adds caching, database indexes, and async processing
# without asking which "faster" matters
@lru_cache(maxsize=1000)
async def search(query: str) -> List[Result]:
    # ... 200 lines of optimization code
```

**✅ 本来あるべき流れ**

```
"Make the search faster" could mean:

1. **Faster response time** (< 100ms instead of 500ms)
   - Add database indexes
   - Cache frequent queries
   - Estimated effort: 2 hours

2. **Handle more concurrent searches** (throughput)
   - Add async/await
   - Connection pooling
   - Estimated effort: 4 hours

3. **Faster perceived speed** (UX)
   - Show partial results immediately
   - Progressive loading
   - Estimated effort: 3 hours

Current search takes ~500ms for typical queries. 
Which aspect matters most for your use case?
```

---

## 2. シンプルさ優先

### 例 1: 過剰な抽象化

**ユーザーの依頼:** "Add a function to calculate discount"

**❌ LLM がやりがちなこと（過剰設計）**

```python
from abc import ABC, abstractmethod
from enum import Enum
from typing import Protocol, Union
from dataclasses import dataclass

class DiscountStrategy(ABC):
    @abstractmethod
    def calculate(self, amount: float) -> float:
        pass

class PercentageDiscount(DiscountStrategy):
    def __init__(self, percentage: float):
        self.percentage = percentage
    
    def calculate(self, amount: float) -> float:
        return amount * (self.percentage / 100)

class FixedDiscount(DiscountStrategy):
    def __init__(self, fixed_amount: float):
        self.fixed_amount = fixed_amount
    
    def calculate(self, amount: float) -> float:
        return min(self.fixed_amount, amount)

@dataclass
class DiscountConfig:
    strategy: DiscountStrategy
    min_purchase: float = 0.0
    max_discount: float = float('inf')

class DiscountCalculator:
    def __init__(self, config: DiscountConfig):
        self.config = config
    
    def apply_discount(self, amount: float) -> float:
        if amount < self.config.min_purchase:
            return 0
        discount = self.config.strategy.calculate(amount)
        return min(discount, self.config.max_discount)

# Usage requires 30+ lines of setup for a simple calculation
```

**✅ 本来あるべき流れ（シンプル）**

```python
def calculate_discount(amount: float, percent: float) -> float:
    """Calculate discount amount. percent should be 0-100."""
    return amount * (percent / 100)

# Usage
discount = calculate_discount(100.0, 10.0)  # $10 off
```

**複雑さを足すタイミング:** 複数の割引タイプが本当に必要になったときだけ。その要件が後で出てきたら、その時点でリファクタリングする。

### 例 2: 先回りした機能

**ユーザーの依頼:** "Save user preferences to database"

**❌ LLM がやりがちなこと（不要な機能追加）**

```python
class PreferenceManager:
    def __init__(self, db, cache=None, validator=None):
        self.db = db
        self.cache = cache or InMemoryCache()
        self.validator = validator or DefaultValidator()
    
    def save(self, user_id: int, prefs: dict, 
             merge: bool = True, 
             validate: bool = True,
             notify: bool = False) -> bool:
        """Save preferences with optional merging, validation, and notifications."""
        
        if validate:
            errors = self.validator.validate(prefs)
            if errors:
                raise ValidationError(errors)
        
        existing = self.get(user_id) if merge else {}
        
        if merge:
            existing.update(prefs)
            prefs = existing
        
        self.db.execute(
            "UPDATE users SET preferences = ? WHERE id = ?",
            (json.dumps(prefs), user_id)
        )
        
        if self.cache:
            self.cache.set(f"prefs:{user_id}", prefs)
        
        if notify:
            self.notify_preference_change(user_id, prefs)
        
        return True
    
    def notify_preference_change(self, user_id: int, prefs: dict):
        # Another 30 lines for a feature nobody asked for
        pass
```

**✅ 本来あるべき流れ（依頼された分だけ）**

```python
def save_preferences(db, user_id: int, preferences: dict):
    """Save user preferences to database."""
    db.execute(
        "UPDATE users SET preferences = ? WHERE id = ?",
        (json.dumps(preferences), user_id)
    )
```

**必要になったら後で足すもの:** キャッシュ（性能が問題になったら）、バリデーション（不正データが出たら）、マージ（要件が出てきたら）。

---

## 3. 外科的に変更する

### 例 1: ついでリファクタリング

**ユーザーの依頼:** "Fix the bug where empty emails crash the validator"

**❌ LLM がやりがちなこと（やりすぎ）**

```diff
  def validate_user(user_data):
-     # Check email format
-     if not user_data.get('email'):
+     """Validate user data."""
+     email = user_data.get('email', '').strip()
+     
+     # Validate email
+     if not email:
          raise ValueError("Email required")
-     
-     # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email or '.' not in email.split('@')[1]:
          raise ValueError("Invalid email")
      
-     # Check username
-     if not user_data.get('username'):
+     # Validate username
+     username = user_data.get('username', '').strip()
+     if not username:
          raise ValueError("Username required")
+     if len(username) < 3:
+         raise ValueError("Username too short")
+     if not username.isalnum():
+         raise ValueError("Username must be alphanumeric")
      
      return True
```

**問題点:**
- バグ修正を超えて email validation を「改善」している
- 頼まれていない username validation を追加している
- コメントを変えている
- docstring を追加している

**✅ 本来あるべき流れ（外科的）**

```diff
  def validate_user(user_data):
      # Check email format
-     if not user_data.get('email'):
+     email = user_data.get('email', '')
+     if not email or not email.strip():
          raise ValueError("Email required")
      
      # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email:
          raise ValueError("Invalid email")
      
      # Check username
      if not user_data.get('username'):
          raise ValueError("Username required")
      
      return True
```

**変えたのはここだけ:** 空の email を扱うために必要な行だけ。

### 例 2: スタイルのズレ

**ユーザーの依頼:** "Add logging to the upload function"

**❌ LLM がやりがちなこと（全体を整形し直す）**

```diff
- def upload_file(file_path, destination):
+ def upload_file(file_path: str, destination: str) -> bool:
+     """Upload file to destination with logging."""
+     logger.info(f"Uploading {file_path} to {destination}")
+     
      try:
-         with open(file_path, 'rb') as f:
-             data = f.read()
-         
-         response = requests.post(destination, files={'file': data})
-         
-         if response.status_code == 200:
-             return True
-         else:
-             return False
+         with open(file_path, "rb") as f:
+             data = f.read()
+         response = requests.post(destination, files={"file": data})
+         success = response.status_code == 200
+         
+         if success:
+             logger.info(f"Upload successful: {file_path}")
+         else:
+             logger.error(f"Upload failed: {file_path}, status={response.status_code}")
+         
+         return success
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f"Upload error for {file_path}: {e}")
          return False
```

**問題点:**
- クォートスタイルを変えている（'' から ""）
- 頼まれていない型ヒントを追加している
- docstring を追加している
- 空白の整形を変えている
- 真偽値の返し方まで変えている

**✅ 本来あるべき流れ（既存スタイルに合わせる）**

```diff
+ import logging
+ 
+ logger = logging.getLogger(__name__)
+ 
  def upload_file(file_path, destination):
+     logger.info(f'Starting upload: {file_path}')
      try:
          with open(file_path, 'rb') as f:
              data = f.read()
          
          response = requests.post(destination, files={'file': data})
          
          if response.status_code == 200:
+             logger.info(f'Upload successful: {file_path}')
              return True
          else:
+             logger.error(f'Upload failed: {file_path}, status={response.status_code}')
              return False
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f'Upload error: {file_path}')
          return False
```

**合わせている点:** シングルクォート、型ヒントなし、既存の真偽値パターン、空白スタイル。

---

## 4. 目標駆動で進める

### 例 1: 曖昧 vs 検証可能

**ユーザーの依頼:** "Fix the authentication system"

**❌ LLM がやりがちなこと（曖昧な進め方）**

```
I'll fix the authentication system by:
1. Reviewing the code
2. Identifying issues
3. Making improvements
4. Testing the changes

[Proceeds to make changes without clear success criteria]
```

**✅ 本来あるべき流れ（検証可能な目標）**

```
To "fix authentication," I need to define success criteria. 
What specific issue are we solving?

If the issue is "users stay logged in after password change":

Plan:
1. Write test: Change password → verify old session invalidated
   Verify: Test fails (reproduces bug)

2. Implement: Invalidate sessions on password change
   Verify: Test passes

3. Check edge cases: Multiple active sessions, concurrent changes
   Verify: Additional tests pass

4. Verify no regression: Existing auth tests still pass
   Verify: Full test suite green

Current test coverage for auth: [shows coverage]
What's the specific auth issue you're seeing?
```

### 例 2: 検証付きの多段階実装

**ユーザーの依頼:** "Add rate limiting to the API"

**❌ LLM がやりがちなこと（一気に全部やる）**

```python
# Implements full rate limiting with Redis, multiple strategies,
# configuration system, and monitoring in one 300-line commit
# No clear verification steps
```

**✅ 本来あるべき流れ（段階的に検証する）**

```
Plan for rate limiting:

1. Add basic in-memory rate limiting (single endpoint)
   Verify: 
   - Test: 100 requests → first 10 succeed, rest get 429
   - Manual: curl endpoint 11 times, see rate limit error

2. Extract to middleware (apply to all endpoints)
   Verify:
   - Test: Rate limits apply to /users and /posts
   - Existing endpoint tests still pass

3. Add Redis backend (for multi-server)
   Verify:
   - Test: Rate limit persists across app restarts
   - Test: Two app instances share rate limit counter

4. Add configuration (rates per endpoint)
   Verify:
   - Test: /search allows 10/min, /users allows 100/min
   - Config file parsed correctly

Each step is independently verifiable and deployable.
Start with step 1?
```

### 例 3: テストファーストの検証

**ユーザーの依頼:** "The sorting breaks when there are duplicate scores"

**❌ LLM がやりがちなこと（再現せずに修正する）**

```python
# Immediately changes sort logic without confirming the bug
def sort_scores(scores):
    return sorted(scores, key=lambda x: (-x['score'], x['name']))
```

**✅ 本来あるべき流れ（まず再現する）**

```python
# 1. First, write a test that reproduces the issue
def test_sort_with_duplicate_scores():
    """Test sorting when multiple items have same score."""
    scores = [
        {'name': 'Alice', 'score': 100},
        {'name': 'Bob', 'score': 100},
        {'name': 'Charlie', 'score': 90},
    ]
    
    result = sort_scores(scores)
    
    # The bug: order is non-deterministic for duplicates
    # Run this test multiple times, it should be consistent
    assert result[0]['score'] == 100
    assert result[1]['score'] == 100
    assert result[2]['score'] == 90

# Verify: Run test 10 times → fails with inconsistent ordering

# 2. Now fix with stable sort
def sort_scores(scores):
    """Sort by score descending, then name ascending for ties."""
    return sorted(scores, key=lambda x: (-x['score'], x['name']))

# Verify: Test passes consistently
```

---

## アンチパターンまとめ

| 原則 | アンチパターン | 修正 |
|-----------|-------------|-----|
| 実装前に考える | ファイル形式、フィールド、スコープを黙って決める | 前提を明示して確認を求める |
| シンプルさ優先 | 単一の割引計算に strategy pattern を使う | 複雑さが本当に必要になるまで関数 1 つで済ませる |
| 外科的に変更する | バグ修正中にクォートを整形し、型ヒントを追加する | 報告された問題を直す行だけを変更する |
| 目標駆動で進める | "I'll review and improve the code" | "Write test for bug X → make it pass → verify no regressions" |

## 重要な洞察

「複雑すぎる」例は、ぱっと見では間違っていません。デザインパターンやベストプラクティスに従っています。問題は **タイミング** です。必要になる前に複雑さを足してしまうことで、次のことが起きます。

- コードが理解しづらくなる
- バグが増える
- 実装に時間がかかる
- テストしづらくなる

「シンプルな」版は次の点で優れています。
- 理解しやすい
- 実装が速い
- テストしやすい
- 複雑さが本当に必要になった時点で後からリファクタリングできる
