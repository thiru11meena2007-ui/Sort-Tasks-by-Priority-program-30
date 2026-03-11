# Sort-Tasks-by-Priority-program-30

tasks = [
    {"task": "Complete assignment", "priority": 2},
    {"task": "Eat breakfast", "priority": 3},
    {"task": "Study for exam", "priority": 1}
]

# Bubble sort ascending priority
n = len(tasks)
for i in range(n):
    for j in range(0, n-i-1):
        if tasks[j]["priority"] > tasks[j+1]["priority"]:
            tasks[j], tasks[j+1] = tasks[j+1], tasks[j]

for t in tasks:
    print(t["task"], "(Priority:", t["priority"], ")")


    Study for exam (Priority: 1 )
Complete assignment (Priority: 2 )
Eat breakfast (Priority: 3 )
