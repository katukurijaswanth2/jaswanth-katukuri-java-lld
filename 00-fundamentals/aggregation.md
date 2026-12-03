# Aggregation

> A **special case of association**: a whole-part (HAS-A) relationship where the **part can exist independently of the whole**. The whole groups/manages parts but does **not own their lifecycle**.

Examples: `Team` has `Player`s, `Department` has `Professor`s, `ReadingClub` has `Reader`s, `Library` has `Book`s (books can exist elsewhere).

```java
class Player {
    private final String name;
    Player(String name) { this.name = name; }
}

class Team {
    private final String teamName;
    private final List<Player> players = new ArrayList<>();   // references only

    Team(String teamName) { this.teamName = teamName; }

    void addPlayer(Player p) { players.add(p); }              // player created OUTSIDE
}

Player p1 = new Player("Virat");   // exists on its own
Team t = new Team("India");
t.addPlayer(p1);
t = null;                          // team gone, p1 still alive and can join another team
```

**Key marker:** parts are **created outside** and **passed in** (constructor / `add` method).

**UML:** hollow (empty) diamond on the **whole** side: `Team ◇──── Player`.

## Aggregation vs Association
| Association | Aggregation |
|---|---|
| General relationship, no whole-part meaning | Whole-part meaning |
| "knows / uses" | "has / groups" |

## Aggregation vs Composition
| Aggregation | Composition |
|---|---|
| Part survives without the whole | Part cannot exist without the whole |
| Part created outside, injected | Part created **inside** the whole |
| Hollow diamond | Filled diamond |

> **Practical tip:** the line between association and aggregation is blurry, and interviewers rarely require it. If unsure, call it **association**.

See also: [association](../association/README.md), [composition](../composition/README.md)