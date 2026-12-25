# Changelog

## 0.3.0
- Fix: a quest item that later quests of the same chain still need could be offered for deletion. Reported for the
  Extra-Dimensional Ghost Revealer of the Tier 0.5 chain, which was offered after its first quest.
  The addon now follows the quest chain: an item is only offered once no quest that follows one of its quests is
  still ahead of you. When the last quest of a chain is handed in, leftovers of earlier quests are asked about then.
- The Extra-Dimensional Ghost Revealer is on a built-in list and is never offered.
- Your own Keep list: `/qit keep <item ID or shift-clicked link>` protects an item, `/qit keep` lists them,
  `/qit unkeep <item>` removes one. Pressing Keep in the question puts the item on the same list.
- `/qit check <item>` says whether an item would be offered and, if not, which quest is in the way.
- If you deleted the Ghost Revealer: as reported by 64Poulpi, Mux Manascrambler in Gadgetzan hands out a new one.

## 0.2.2
- QuestieDB is now a required dependency on CurseForge. The CurseForge app installs it with Quest Item Tip.
  QuestieDB is a separate addon; it does not come with Questie, and Questie is not needed.
- The addon itself is unchanged and still runs without QuestieDB, with less: only quests in your log, no delete question.

## 0.2.1
- Fix: the Delete button tried to destroy every stack of a leftover quest item in one click. The game allows one
  delete per click and blocked the rest. Delete now destroys one stack per click and stays open, counting down,
  until all are gone.

## 0.2.0
- First public version for WoW: Forever.
- Item tooltips name the quests an item belongs to: needed for, used for, provided for, starts or related to a quest.
- Each line shows the state of that quest: in your log with progress, not started, the level it opens at, or completed.
- Knows quests that are not in your log yet (needs QuestieDB, which ships with Questie).
- Quests of the other faction or another class are hidden by default (`/qit other`).
- After you hand a quest in, asks whether to delete quest items of it that no open quest needs any more.
  Keys, reagents, gear, quest rewards and items of repeatable quests are never offered.
- `/qit cleanup` checks your whole bags for such leftovers, `/qit ask` turns the question off.
