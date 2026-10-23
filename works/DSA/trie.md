### Trie

A Trie, also known as a prefix tree, is a tree-like data structure used to efficiently store and retrieve keys in a dataset of strings. It is commonly used for tasks like autocomplete, spell checking, and prefix-based searches.

**Key Operations**:
1. **Insert**: Add a word to the Trie.
2. **Search**: Check if a word exists in the Trie.
3. **Starts With**: Check if there is any word in the Trie that starts with a given prefix.

- **Time Complexity**:
  - Insert: O(m), where m is the length of the word.
  - Search: O(m), where m is the length of the word.
  - Starts With: O(m), where m is the length of the prefix.
- **Space Complexity**: O(n * m), where n is the number of words and m is the average length of the words.
- **Video**: [Trie](https://youtu.be/AWnBa91lThI)
- **Sample Problem**: [Implement Trie (Prefix Tree)](https://www.geeksforgeeks.org/problems/longest-valid-word-with-all-prefixes/1)

Trie DS generally has 2 usages - 
1. **Storing a set of strings**: Efficiently store and check for the existence of words (eg: substring search, prefix search, etc..).
2. **Storing Binary Data**: Tries can also be used to store binary representations of data, such as IP addresses or binary strings, allowing efficient prefix-based queries and lookups. eg: [Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)

**General Idea**
1. Initialize the root of the Trie as an empty node.
2. To insert a word, start from the root and follow the path corresponding to each character of the word. Create new nodes as needed.
3. To search for a word, start from the root and follow the path corresponding to each character. If the path exists and ends at a node marked as the end of a word, the word exists in the Trie.
4. To check for a prefix, start from the root and follow the path corresponding to each character of the prefix. If the path exists, there is at least one word with that prefix.

**Problem Agnostic Solution:**
```python
class TrieNode:
    def __init__(self):
        self.children = [None] * 26
        self.isEnd = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root

        for letter in word:
            idx = ord(letter) - ord('a')

            if node.children[idx] == None:
                node.children[idx] = TrieNode()

            node = node.children[idx]

        node.isEnd = True

    def search(self, word):
        node = self.root

        for letter in word:
            idx = ord(letter) - ord('a')

            if node.children[idx] == None:
                return False

            node = node.children[idx]

        return node.isEnd

    def startsWith(self, word):
        node = self.root

        for letter in word:
            idx = ord(letter) - ord('a')

            if node.children[idx] == None:
                return False

            node = node.children[idx]

        return True

    def delete(self, word):
        def _delete(node, word, depth):
            if not node:
                return False

            if depth == len(word):
                if node.isEnd:
                    node.isEnd = False
                    return not any(node.children)
                return False

            idx = ord(word[depth]) - ord('a')
            if _delete(node.children[idx], word, depth + 1):
                node.children[idx] = None
                return not node.isEnd and not any(node.children)
            return False

        _delete(self.root, word, 0)
```

For Binary Trie, each node has only two children representing 0 and 1 instead of 26 for each alphabet character. The implementation is similar, but the index calculation changes to use the binary digit directly.

```python
class BinaryTrieNode:
    def __init__(self):
        self.children = [None] * 2
        self.isEnd = False

class BinaryTrie:
    def __init__(self):
        self.root = BinaryTrieNode()

    def insert(self, word):
        node = self.root
        for bit in word:
            idx = int(bit)
            if node.children[idx] == None:
                node.children[idx] = BinaryTrieNode()
            node = node.children[idx]
        node.isEnd = True

    def search(self, word):
        node = self.root
        for bit in word:
            idx = int(bit)
            if node.children[idx] == None:
                return False
            node = node.children[idx]
        return node.isEnd

    def startsWith(self, word):
        node = self.root
        for bit in word:
            idx = int(bit)
            if node.children[idx] == None:
                return False
            node = node.children[idx]
        return True

    def delete(self, word):
        def _delete(node, word, depth):
            if not node:
                return False

            if depth == len(word):
                if node.isEnd:
                    node.isEnd = False
                    return not any(node.children)
                return False

            idx = int(word[depth])
            if _delete(node.children[idx], word, depth + 1):
                node.children[idx] = None
                return not node.isEnd and not any(node.children)
            return False

        _delete(self.root, word, 0)
```