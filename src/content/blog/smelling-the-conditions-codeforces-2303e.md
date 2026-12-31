---
title: 'Smelling the conditions: Codeforces 2303E'
description: 'On this problem I practised something I call smelling the conditions. Find a bound, ask why it is true, and reason from there.'
pubDate: 'Dec 31 2026'
tags: ['competitive-programming', 'signals-and-systems']
---

In contests I often have an intuition as to how to start, but sometimes I genuinely don’t know what to do. So on this problem I practised something else, which I call **smelling the conditions**. Find a bound, ask why it’s true, and reason from there.

This problem is a good example. It’s rated 2100, which I should be able to have at least some intuition for, not completely zero. I think this problem is worth a blog because I also found a clever little inspiration from my signals classes as I progressed through it.

> I literally had no intuition. What do I do?

Here is what I did, wrong turns included. It’s more of an exploration towards the solution than the solution itself: the documentation of smelling each condition.

> Indented lines like this are what was going through my head.

Everything else is the explanation.

## The problem

[Codeforces 2303E](https://codeforces.com/contest/2303/problem/E) gives you a tree and a target count for every vertex, and asks for ranks that hit all of them at once.

- Assign the ranks 1 to n to the vertices, each used once.
- Root the tree at r. A vertex is **respected** if its rank beats every other rank in its subtree. A vertex with nothing below it is always respected.
- For every r, rooting at r must give exactly c\_r respected vertices. Print any valid ranks, or -1.

For example, put ranks 2 3 1 on the path 1-2-3. Rooting at each vertex in turn gives c = (2, 3, 2):

![Diagram: The same ranks give a different count for each root (Ranks 2 3 1 on the path 1-2-3, rooted three ways)](../../assets/blog/smelling-the-conditions/chart-8e2da108c28e842f.png)

The problem asks for the reverse. You get the tree and c, and have to find the ranks:

![Diagram: You get the c values and have to find the ranks (Five of the sample tests)](../../assets/blog/smelling-the-conditions/chart-b596abf58c934619.png)

## 1. Stuck on “it depends if it’s the root”

Each c\_r counts over the whole tree, so one value says almost nothing about any single vertex. And all n of them have to hold at once.

The natural thing to try was comparing two neighbours, u and v.

> Rooting at u forces me to consider v’s subtrees. Rooting at v forces me to consider u’s. It depends if it is a root or not, idk.

I couldn’t find anything local to hold on to.

The only solid fact I had was about leaves. A leaf is always respected unless it’s the root, so:

- c\_r is at least leaves - 1
- c\_r is at most n

> True, but very loose. I’m struggling to even understand what is valid.
>
> I was having a hard time breaking this beast of a problem.

## 2. Going forwards instead

> Maybe reverse the condition? Suppose I had a permutation and placed it on a tree. What c comes out?

Going from ranks to c is easy, so I could list every case for the path 1-2-3:

| Ranks | c |
| --- | --- |
| 1 2 3 | 1 2 3 |
| 1 3 2 | 2 3 2 |
| 2 1 3 | 1 2 2 |
| 2 3 1 | 2 3 2 |
| 3 1 2 | 2 2 1 |
| 3 2 1 | 3 2 1 |

Now I had real examples of valid c.

> But why do these come out, and never something like 2 2 2?

## 3. One question per node

To answer that, I needed notation. My first try was comparing arbitrary pairs of vertices: P(u, v) = 1 if u is the biggest on the path from u to v.

> If u beats v and v loses to k, what do I know about u against k? Nothing.

Nothing useful came out of pairs. I was having a hard time encoding the c value at all, so I tried thinking about something like a 0/1 function and summing it up.

> I took inspiration from the unit step function from my signals classes. It’s sort of a sum of binary logic.
>
> wow my engphys background is finally useful for inspiration (my gpa in that class is cooked)

If you haven’t met it, the unit step function is 0 before t = 0 and 1 from then on. (This u has nothing to do with the vertex u later.)

$$
u(t) = \begin{cases} 1 & t \ge 0 \\ 0 & t < 0 \end{cases}
$$

> Hmmm i was thinking how do I express the repeated subtree queries to kind of easily remove overlaps..? How do i encode a direction in my function?

Taking inspiration from the unit step, I made the same kind of switch: q(node, par) is 1 when node beats its whole subtree. par is the neighbour it came from, and naming it sets the direction. On a tree, par does the job of the vis array in a BFS or DFS: you never step back through it, so everything you can reach is exactly the subtree. So q needs no fixed root. Rooting at r only decides which neighbour is par for each node.

$$
q(\text{node}, \text{par}) = \begin{cases} 1 & \text{node beats everyone it can reach without going through par} \\ 0 & \text{otherwise} \end{cases}
$$

For the root, par = -1.

That is exactly what “respected” means, so c\_r becomes a plain sum with one term per vertex:

$$
\begin{aligned} c_r = {} & q(r, -1) \\ & + q(\text{neigh}_1(r),\, r) + q(\text{neigh}_2(r),\, r) + \dots \\ & + q(\text{neigh}_1(\text{neigh}_1(r)),\, \text{neigh}_1(r)) + q(\text{neigh}_2(\text{neigh}_1(r)),\, \text{neigh}_1(r)) + \dots \\ & + \dots \end{aligned}
$$

Line by line, that is:

1. the root against everyone
2. each neighbour of the root, with the root as its parent
3. the neighbours of those neighbours, not counting the one I came from
4. and so on, until every vertex has appeared once

Written short:

$$
c_r = \sum_{x} q\big(x,\ \text{parent of } x \text{ when rooted at } r\big)
$$

> I found this really elegant. The count is about the whole tree, but each term only cares about one node and which way is up. Encoding the tree as queries like this felt really novel to me, and I came up with the q(node, par) idea myself. Yey!

## 4. Cut one edge into A and B

> Arbitrary pairs got me nowhere. What about c\_u - c\_v for two neighbours? I was trying to find more about the local condition, smell the bound... somewhere.

Now that c is a sum, I can subtract and see what’s left. Cut edge u-v. A is u’s side without u, and B is v’s side without v.

![Diagram: Cutting edge u-v leaves two regions, A and B (Regions A and B on one edge)](../../assets/blog/smelling-the-conditions/chart-081bc6764fb63247.png)

Write each count as a sum of q terms. Let ΣA and ΣB be the respected vertices counted inside each region.

$$
\begin{aligned} c_u &= q(u,-1) + q(v,u) + \Sigma_A + \Sigma_B \\ c_v &= q(v,-1) + q(u,v) + \Sigma_A + \Sigma_B \end{aligned}
$$

A vertex inside A has the same parent whether the root is u or v, so its term never changes. The same goes for B. So both sums cancel in c\_u - c\_v.

Only four terms are left:

$$
\Delta = c_u - c_v = q(u,-1) - q(v,-1) + q(v,u) - q(u,v)
$$

> Four terms of 0 or 1. So the difference is at most 2?

That was my first bound, and it’s too loose. Going through the cases gives a tighter one.

> q(u, -1) and q(v, -1) are really asking one question: am I the global max? So the global max let itself be known.

**GM is the global max: the vertex with rank n.** It’s the only vertex that beats everyone, so q(u, -1) and q(v, -1) can’t both be 1. Wherever the GM is, it decides all but one of the terms:

| GM is | q(u, -1) | q(v, -1) | q(v, u) | q(u, v) | What’s left of Δ | Δ |
| --- | --- | --- | --- | --- | --- | --- |
| v | 0 | 1 | 1 | ? | -q(u, v) | 0 or -1 |
| u | 1 | 0 | ? | 1 | q(v, u) | 0 or +1 |
| in A | 0 | 0 | ? | 0 | q(v, u) | 0 or +1 |
| in B | 0 | 0 | 0 | ? | -q(u, v) | 0 or -1 |

So |Δ| <= 1 on every edge.

> great i proved something useless abs(cu - cv) <= 1 always

It felt useless because impossible inputs still pass it, like c = (2, 2) on two vertices. But taking the absolute value threw information away. The structure was in the cases.

> The problem did not reveal itself until I slowly cracked c\_u - c\_v.

## 5. A compass for the GM

The table goes from the GM to Δ. But I’m given c, so I know Δ and want the GM. I needed to read it the other way.

> Looking back at the table, what does +1 mean? What does -1 mean? And 0?

- **+1:** GM is u or in A, and v beats all of B.
- **-1:** GM is v or in B, and u beats all of A.
- **0:** GM could be on either side. Either v loses to something in B, or u loses to something in A.

Here is the same thing as inequalities. max(A) is the biggest rank in region A, and max(B) is the biggest rank in region B. The letters u and v stand for their own ranks.

![Diagram: +1 and -1 point at the GM, and 0 does not (What each Δ says, by where the GM is)](../../assets/blog/smelling-the-conditions/chart-8710d9d23c9c0b85.png)

A signed edge works like a compass. It tells me which side the GM is on, and it gives me an inequality on real ranks, which is what I couldn’t get at the start.

A 0 doesn’t point anywhere.

> i mean we only get useful info if it is signed, if it gives 0 no useful info :(

On paper I wrote “? weak” next to it and moved on. It turned out to be the line that mattered most.

## 6. One blob, and thinking I was done

> So the compass leads me to one blob. It’s like falling into the region with the max c.

The compass always points towards the higher c. Follow it from anywhere and you end up in the region where c is highest, and the GM has to be there.

> necessary condition we must have 1 maximum cr, and it must be a single continuous region otherwise, there are 2 max ranks which are the same this is false

**Two or more peaks are impossible.** Walking from one region of highest c to another, I would have to go down and then go up again. But moving away from the GM, c can never go up, so a second peak can’t happen. So:

- the vertices with the highest c form a single connected blob
- every edge inside the blob has Δ = 0
- the GM is somewhere in the blob, because c never goes up as you walk away from the GM

Here are the blobs in two of the test cases, 4 4 and 2 2 2:

![Diagram: The highest c values form one blob, and the GM is inside it (The blobs in samples 3 and 5)](../../assets/blog/smelling-the-conditions/chart-f0857e2155c9c4c8.png)

Then I got ahead of myself:

> wait thats clearly sufficient, we already showed the negative is contradictory

It isn’t. c = (2, 2) on two vertices passes everything above and is still impossible. So does c = (2, 1, 1) on a star with centre 1. Reaching a contradiction from “not P” only proves that P is **necessary**.

> So it’s like curl. If the curl is zero, the field may or may not be conservative, because the domain could have a hole in it.

I had found my “zero curl”. I was still missing the condition about the hole. The way to find it was to try building an answer and see where it gets stuck.

## 7. Pretend I know where the GM is

This is where I was stuck the longest. I kept rewriting the same line:

> 0 means v < max(B) or u < max(A)... grrr what am i missing

The nudge that got me out was a question:

> okay suppose i had max, does it help me in anyway in getting the answer from construction?
>
> So now fix the max somewhere. What does that imply with my table?

![Diagram: Once the GM is placed, a 0 says exactly one thing (A 0 edge, with the GM on each side)](../../assets/blog/smelling-the-conditions/chart-2ed98b050aeb2c2c.png)

Half of the table disappears:

- **GM on u’s side:** Δ is +1 or 0, and it’s about v. Does v beat B, or lose to it?
- **GM on v’s side:** Δ is -1 or 0, and it’s about u. Does u beat A, or lose to it?

The “or” was only there because I hadn’t fixed the GM.

> From assuming I had the GM, it forces the values I need to pick for u or v. I can be greedy.

So I wrote out what has to be true in every case, and what I’d pick to make it true:

| Δ | GM is in | Necessary condition | My pick |
| --- | --- | --- | --- |
| +1 | A ∪ {u} | max(B) < v < max(A ∪ {u}) | v gets the biggest available |
| -1 | B ∪ {v} | max(A) < u < max(B ∪ {v}) | u gets the biggest available |
| 0 | A ∪ {u} | v < max(B) < max(A ∪ {u}) | v gets the smallest available |
| 0 | B ∪ {v} | u < max(A) < max(B ∪ {v}) | u gets the smallest available |

The inequalities are **necessary conditions**. Every valid answer has to obey them, so if one can’t be satisfied, that placement of the GM is dead.

They don’t prove an answer exists. For that, I have to build ranks that obey all of them at once, and that’s the job of the last column.

Looking at this table is what led me to root at the max.

> Whether I pick for u or for v only depends on which side the GM is on. If I root at the GM, it’s always on the parent’s side. So rooting at the max enforces an order!

## 8. Root at the GM and be greedy

Place the GM on a blob vertex, say u, and root the tree there. Each neighbour of u is a v. Going further down, each v becomes the u for its own children.

The GM is now on the parent’s side of every edge, so only the first and third rows of the last table are left. Each vertex v below the root gets one instruction from the edge above it:

| c\_u - c\_v, with u the parent of v | Necessary condition | Instruction for v | Rank to give v |
| --- | --- | --- | --- |
| +1 | max(B) < v < max(A ∪ {u}) | beat everything below you | the biggest rank left |
| 0 | v < max(B) < max(A ∪ {u}), so B can’t be empty | lose to something below you | the smallest rank left |
| anything else | can’t be satisfied | none | print -1 |

I hand out ranks with a BFS from the GM, so a parent always picks before its children. That order is what makes the greedy work. When v picks, everything below it is still waiting, so:

- a +1 vertex takes the biggest rank left and beats everything below it
- a 0 vertex takes the smallest rank left, so anything below it will beat it

> initially i thought another constraint would be that the orders could not find themselves, but that quickly resolved itself through hand written work

## 9. Which blob vertex gets the GM?

> Picking any max will work...?

Every blob vertex looks the same if you only look at c, so I drew examples to test it. They all worked.

But they only worked because I had drawn every leaf outside the blob. Here is what happens when a leaf is in it:

![Diagram: A leaf in the blob has to be the GM (Same tree, same c = 3 3 2 2, two choices of GM)](../../assets/blog/smelling-the-conditions/chart-4f635c88d8a338a0.png)

The answer was in my own necessary condition the whole time. For a 0 edge with the GM on u’s side, this has to hold:

**v < max(B) < max(A ∪ {u})**

The v < max(B) part says that v has to **lose to something below it**, because B is everything below v.

A leaf has nothing below it. B is empty, so there is no max(B), and v has nothing to lose to. Giving v the smallest rank doesn’t help.

**Rooted at the GM, a 0 edge can never end at a leaf. v < max(B) needs something underneath v, and a leaf has nothing underneath.**

A necessary condition that can’t be satisfied means the GM can’t go there.

> OH it was staring right at me

> So the condition that must be true is that delta cannot be 0 at a leaf. It comes straight from the necessary condition I wrote.

B is empty for every leaf, wherever it is in the tree. The only leaf that escapes is the GM, because it has no edge above it. So **every leaf except the GM needs a +1**. If any other leaf has a 0, print -1.

Every blob vertex except the GM has a 0, so this also decides where the GM goes:

- **The blob has one leaf:** the GM must go there. Anywhere else, that leaf gets a 0 it can’t obey.
- **The blob has two or more leaves:** print -1. They would all need to be the GM. This is what kills c = (2, 2).
- **The blob has no leaf:** any blob vertex works.[\*](#-why-any-vertex-works-in-a-blob-with-no-leaf)

## 10. One check left

Take the path 1-2-3 with c = (3, 3, 2). It passes every check I have so far, but it isn’t in my table from step 2. The star from step 6 with c = (2, 1, 1) gets through too.[\*\*](#-my-earlier-check-for-the-star)

They slip through because my checks are about differences. (3, 3, 2) is just the valid (2, 2, 1) with 1 added everywhere, so both give the same ranks, 3 1 2.

> Wait, just solve for 1 c directly: the c of the max. You can do that in 1 BFS.

One vertex is enough, because my ranks already get every difference right:

- **It matches:** every other c matches too, so the ranks are a valid answer.
- **It doesn’t match:** print -1. Rooted at the GM, the differences alone decide who is respected, so no other ranks could give a different count. Here, c\_1 asks for 3, but only 2 vertices are respected.

Every condition so far was necessary. With this last check, they are also sufficient: if c passes all of them, the BFS ranks are a valid answer.

## Consolidation

Every necessary condition. If any of these fails, print -1.

1. **Neighbours differ by at most 1:** \|c\_u - c\_v\| <= 1 on every edge. (step 4)
2. **The highest c values form one blob.** Two blobs would need two GMs. (step 6)
3. **The blob has at most one leaf.** If it has one, the GM goes there. (step 9)
4. **Rooted at the GM, every edge going down is +1 or 0.** A -1 would put the GM on the child’s side. (steps 5, 8)
5. **Every leaf except the GM has a +1.** A 0 edge can never end at a leaf, because v < max(B) needs something underneath v. (step 9)
6. **The count from the GM matches its c.** If one value is right, the differences make all of them right. (step 10)

![Diagram: Every condition has to hold before the ranks are printed (The flow of logic: 6 conditions, 2 actions)](../../assets/blog/smelling-the-conditions/chart-317ebdf456101a72.png)

Each red arrow is a necessary condition: break it and no answer exists. Making it to the bottom means the ranks work, so together the conditions are sufficient.

## My code

This got AC, in O(n) per test. Each part matches a step above:

- **`dfs`** checks that there is only one blob (step 6).
- **`solve`** picks the GM, a blob leaf if there is one (step 9).
- **`construct`** hands out the ranks with a BFS (step 8), and prints -1 if a leaf gets a 0 (step 9).
- **`check`** counts the respected vertices from the GM (step 10).

My first `check` was wrong. It let a parent pass its max down to its children, so vertices lost to ranks that weren’t below them. Going through the BFS order in reverse fixes that, because every child is finished before its parent.

> also annoying patch work solution w the `n == 1`, i only found this case after the fact but yeah that should be trivial hehehe

<details class="code">
<summary>C++, 223 lines</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii = pair<int, int>;
using pll = pair<long long, long long>;
const ll INF = numeric_limits<ll>::max();
const int inf = numeric_limits<int>::max();
const char nl = '\n', sp = ' ';

void dfs(int node, vector<bool> &vis, vector<ll> &c, vector<vector<ll> > &adj){
    if(!vis[node]){
        vis[node] = true;

        for(int neigh: adj[node]){
            if(c[neigh] == c[node] && !vis[neigh]){
                dfs(neigh,vis,c,adj);
            }
        }
    }
    return;
}

vector<ll> construct(int root, vector<ll> &c, vector<vector<ll> > &adj, int n, vector<bool> &vis, vector<ll> &rootorder){
    queue<int> Q;
    Q.push(root);
    deque<int> nums;
    vector<ll> ranks(n,-1);
    ranks[root] = n;
    for(int i = 1; i <= n-1; i++){
        nums.push_back(i);
    }
    rootorder.push_back(root);
    while(!Q.empty()){
        int curr = Q.front(); Q.pop();
        if(!vis[curr]){
            vis[curr] = true;
            for(int neigh: adj[curr]){
                if(!vis[neigh]){
                    int delta = c[curr] - c[neigh];

                    if(delta == 0 || delta == 1){
                        if(nums.empty()){
                            return {-1};
                        }

                        if(delta == 0){
                            if(adj[neigh].size() == 1){
                                return {-1};
                            }
                            ranks[neigh] = nums.front(); nums.pop_front();
                        } else {
                            ranks[neigh] = nums.back(); nums.pop_back();
                        }
                        rootorder.push_back(neigh);
                        Q.push(neigh);
                    } else {
                        return {-1};
                    }
                }
            }
        }
    }

    for(int elem: ranks){
        if(elem == -1){
            return {-1};
        }
    }

    return ranks;
}

bool check(int root, vector<ll> &rank_answer, vector<ll> &deg, vector<ll> &c, vector<vector<ll> > &adj, vector<bool> &vis, vector<ll> &rootorder){
    int targetvalue = c[root];

    reverse(rootorder.begin(), rootorder.end());

    int n = deg.size();
    vector<ll> mxq(n,-1);

    for(int elem: rootorder){
        mxq[elem] = rank_answer[elem];
    }

    for(int curr: rootorder){
        if(!vis[curr]){
            vis[curr] = true;
            if(mxq[curr] == rank_answer[curr]){
                targetvalue--;
            }

            for(int neigh: adj[curr]){
                if(!vis[neigh]){
                    mxq[neigh] = max(mxq[neigh],mxq[curr]);
                }
            }
        }
    }
    return targetvalue == 0;
}

vector<ll> solve(){
    int n;
    cin >> n;
    vector<ll> c(n,-1);
    for(int i = 0; i < n; i++){
        cin >> c[i];
    }

    vector<vector<ll> > adj(n,vector<ll>());

    vector<pll> E;
    for(int i = 0; i < n-1; i++){
        int u,v;
        cin >> u >> v;
        u--; v--;
        adj[u].push_back(v);
        adj[v].push_back(u);
        E.push_back({u,v});
    }

    if(n == 1){
        return {1};
    }

    //necessary conditions

    for(auto &[u,v]: E){
        if(llabs(c[u] - c[v]) > 1){
            return {-1};
        }
    }

    vector<ll> deg(n,-1);
    int leaves = 0;
    for(int i = 0; i < n; i++){
        deg[i] = adj[i].size();
        if(deg[i] == 1){
            leaves++;
        }
    }

    for(int elem: c){
        if(elem < leaves - 1 || elem > n){
            return {-1};
        }
    }

    //there must be exactly 1 max cc with value maxc

    ll maxc = -1;
    for(int i = 0; i < n; i++){
        maxc = max(maxc, c[i]);
    }

    vector<bool> vis(n,false);

    int count = 0;
    for(int i = 0; i < n; i++){
        if(c[i] == maxc && !vis[i]){
            count++;
            dfs(i, vis, c, adj);

            if(count > 1){
                return {-1};
            }
        }
    }

    int root = -1;

    //find a root that is the leaf if it exists;

    int leafcount = 0;
    for(int i = 0; i < n; i++){
        if(c[i] == maxc && deg[i] == 1){
            root = i;
            leafcount++;
        }
    }

    if(leafcount > 1){
        return {-1};
    }

    if(root == -1){
        for(int i = 0; i < n; i++){
            if(c[i] == maxc){
                root = i;
                break;
            }
        }
    }

    vis.assign(n,false);
    vector<ll> rootorder = {};
    vector<ll> answer = construct(root, c, adj, n, vis, rootorder);

    if(answer[0] == -1){
        return {-1};
    } else {
        vis.assign(n,false);
        if(check(root, answer, deg, c, adj, vis, rootorder)){
            return answer;
        } else {
            return {-1};
        }
    }
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    while(t--){
        vector<ll> ans = solve();
        for(ll elem: ans){
            cout << elem << sp;
        }
        cout << nl;
    }
}
```

</details>

## What I’d tell myself next time

**The biggest lesson: ORGANISE your inequalities.** I had the right ones early on, but they were scattered across my pages. Once I put them in a table, one row per case, I could see that what I pick depends only on where the GM is. That told me to root there, and the greedy followed.

The smaller ones:

- **Local conditions per node scream nothing?** Try edges, not just 2 arbitrary nodes.
- **Too many cases?** Find the one unknown causing them, and pretend you know it.
- **Casework ends in a weak statement?** Go back to the version before you combined it. The structure is in the cases.
- **Contradiction from the negation?** That proves necessary, not sufficient. A construction that always works proves sufficient.
- **Proved a condition?** Ask what it needs in order to be satisfied, then look for where that’s missing. Try empty sets first.
- **All your examples work?** Check what they have in common. Mine all had their leaves in the same place.

## All my inequalities in one place

Next time, get a separate scratch paper with these and reason from them.

| Step | Inequality | When |
| --- | --- | --- |
| 1 | leaves - 1 <= c\_r <= n | every root r |
| 4 | \|c\_u - c\_v\| <= 1 | every edge u-v |
| 5 | max(B) < v < max(A ∪ {u}) | Δ = +1 |
| 5 | max(A) < u < max(B ∪ {v}) | Δ = -1 |
| 5 | v < max(B) or u < max(A) | Δ = 0 |
| 7 | v < max(B) < max(A ∪ {u}) | Δ = 0, GM in A ∪ {u} |
| 7 | u < max(A) < max(B ∪ {v}) | Δ = 0, GM in B ∪ {v} |
| 9 | v < max(B), so B is not empty and v is not a leaf | Δ = 0, rooted at the GM |

## Notation

| Symbol | Meaning |
| --- | --- |
| q(node, par) | 1 if node beats everyone reachable without going through par, else 0. par = -1 means node is the root |
| A | everything behind u, without u, after cutting edge u-v |
| B | everything behind v, without v, after cutting edge u-v |
| Δ | c\_u - c\_v on edge u-v |
| GM | the global max, the vertex with rank n |
| max(A), max(B) | the biggest rank in region A, or in region B |
| blob | the vertices with the highest c |
| leaf | a vertex with one neighbour |

## Scratch work

This is the full working behind the lines marked with asterisks.

### \* Why any vertex works in a blob with no leaf

This is an exchange argument. Take a valid answer with the GM at u, and move the GM to a blob neighbour v:

1. Every other vertex keeps the same parent, so it keeps the same instruction.
2. v becomes the root, so it has no instruction at all.
3. u becomes a 0. It isn’t a leaf, so it still has a neighbour below it to lose to.
4. The count survives too. Rooted at the GM, the respected vertices are the GM plus one vertex per +1 edge. Edge u-v is 0 either way and no other edge changes, so the number of +1 edges is the same, and c\_u = c\_v, so the step 10 check still passes.

Nothing breaks, so v works too. The blob is connected, so I can step from any blob vertex to any other this way.

### \*\* My earlier check for the star

My bound from step 1 can catch the star without building anything.

> If c equals leaves - 1, the max must be on another leaf.

That’s because c\_r = leaves - 1 only happens when r is a leaf and nobody but the other leaves is respected. The GM is always respected, so it has to be one of those other leaves.

This kills the star with centre 1 and c = (2, 1, 1). It has 2 leaves, so c = 1 is leaves - 1. But the blob is just the centre, which isn’t a leaf, so the answer is -1.
