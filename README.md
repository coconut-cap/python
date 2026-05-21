import tkinter as tk
import random

# 窗口设置
WIDTH = 600
HEIGHT = 400
SIZE = 20
SPEED = 100

# 创建窗口
root = tk.Tk()
root.title("贪吃蛇")

canvas = tk.Canvas(root, width=WIDTH, height=HEIGHT, bg="black")
canvas.pack()

# 初始蛇
snake = [(100, 100), (80, 100), (60, 100)]
direction = "Right"

# 食物
food = None

# 分数
score = 0

score_text = canvas.create_text(
    70, 20,
    text=f"分数: {score}",
    fill="white",
    font=("Arial", 16)
)


# 生成食物
def create_food():
    global food

    x = random.randint(0, (WIDTH - SIZE) // SIZE) * SIZE
    y = random.randint(0, (HEIGHT - SIZE) // SIZE) * SIZE

    food = (x, y)


create_food()


# 改变方向
def change_direction(event):
    global direction

    key = event.keysym

    if key == "Up" and direction != "Down":
        direction = "Up"
    elif key == "Down" and direction != "Up":
        direction = "Down"
    elif key == "Left" and direction != "Right":
        direction = "Left"
    elif key == "Right" and direction != "Left":
        direction = "Right"


root.bind("<Key>", change_direction)


# 移动蛇
def move():

    global score
    global food

    head_x, head_y = snake[0]

    if direction == "Up":
        head_y -= SIZE
    elif direction == "Down":
        head_y += SIZE
    elif direction == "Left":
        head_x -= SIZE
    elif direction == "Right":
        head_x += SIZE

    new_head = (head_x, head_y)

    # 撞墙
    if (
        head_x < 0 or
        head_x >= WIDTH or
        head_y < 0 or
        head_y >= HEIGHT
    ):
        game_over()
        return

    # 撞自己
    if new_head in snake:
        game_over()
        return

    snake.insert(0, new_head)

    # 吃到食物
    if new_head == food:
        score += 1
        canvas.itemconfig(score_text, text=f"分数: {score}")
        create_food()
    else:
        snake.pop()

    draw()

    root.after(SPEED, move)


# 绘制
def draw():

    canvas.delete("snake")
    canvas.delete("food")

    # 画蛇
    for x, y in snake:
        canvas.create_rectangle(
            x, y,
            x + SIZE, y + SIZE,
            fill="lime",
            tags="snake"
        )

    # 画食物
    fx, fy = food
    canvas.create_oval(
        fx, fy,
        fx + SIZE, fy + SIZE,
        fill="red",
        tags="food"
    )


# 游戏结束
def game_over():

    canvas.create_text(
        WIDTH // 2,
        HEIGHT // 2,
        text="游戏结束！",
        fill="white",
        font=("Arial", 30)
    )


draw()
move()

root.mainloop()
