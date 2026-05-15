# 06 · Linked List

## When to recognize this pattern
- In-place reversal without extra space
- Cycle detection (Floyd's tortoise and hare)
- Finding the middle node
- Merging sorted lists
- k-th node from end

## Core techniques
- Dummy head node to simplify edge cases: `dummy = ListNode(0); dummy.next = head`
- Slow/fast pointers for middle and cycle detection
- Reverse in-place: `prev, curr = None, head`
- Two-pass for k-th from end, or one-pass with offset pointers

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Two pointers (in-place) | O(n) | O(1) |
| Copy to array first | O(n) | O(n) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
