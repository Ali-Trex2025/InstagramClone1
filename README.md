# InstagramClone1import sqlite3
import tkinter as tk
from tkinter import filedialog, messagebox, simpledialog
from PIL import Image, ImageTk
import os

conn = sqlite3.connect("instagram_clone.db")
c = conn.cursor()
c.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT UNIQUE NOT NULL, password TEXT NOT NULL, profile_pic TEXT)")
c.execute("CREATE TABLE IF NOT EXISTS posts (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, image_path TEXT, caption TEXT, timestamp DATETIME DEFAULT CURRENT_TIMESTAMP, FOREIGN KEY(user_id) REFERENCES users(id))")
c.execute("CREATE TABLE IF NOT EXISTS comments (id INTEGER PRIMARY KEY AUTOINCREMENT, post_id INTEGER, user_id INTEGER, content TEXT, timestamp DATETIME DEFAULT CURRENT_TIMESTAMP, FOREIGN KEY(post_id) REFERENCES posts(id), FOREIGN KEY(user_id) REFERENCES users(id))")
c.execute("CREATE TABLE IF NOT EXISTS likes (id INTEGER PRIMARY KEY AUTOINCREMENT, post_id INTEGER, user_id INTEGER, FOREIGN KEY(post_id) REFERENCES posts(id), FOREIGN KEY(user_id) REFERENCES users(id))")
c.execute("CREATE TABLE IF NOT EXISTS followers (user_id INTEGER, follower_id INTEGER, FOREIGN KEY(user_id) REFERENCES users(id), FOREIGN KEY(follower_id) REFERENCES users(id))")
c.execute("CREATE TABLE IF NOT EXISTS notifications (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER, message TEXT, read INTEGER DEFAULT 0, FOREIGN KEY(user_id) REFERENCES users(id))")
conn.commit()

class InstagramClone:
    def __init__(self, master):
        self.master = master
        master.title("Instagram Clone")
        self.current_user = None
        self.login_screen()
    def clear_screen(self):
        for widget in self.master.winfo_children():
            widget.destroy()
    def login_screen(self):
        self.clear_screen()
        tk.Label(self.master, text="تسجيل الدخول").pack(pady=10)
        tk.Label(self.master, text="اسم المستخدم").pack()
        self.username_entry = tk.Entry(self.master)
        self.username_entry.pack()
        tk.Label(self.master, text="كلمة المرور").pack()
        self.password_entry = tk.Entry(self.master, show="*")
        self.password_entry.pack()
        tk.Button(self.master, text="تسجيل الدخول", command=self.login).pack(pady=5)
        tk.Button(self.master, text="إنشاء حساب جديد", command=self.register_screen).pack()
    def register_screen(self):
        self.clear_screen()
        tk.Label(self.master, text="إنشاء حساب").pack(pady=10)
        tk.Label(self.master, text="اسم المستخدم").pack()
        self.reg_username = tk.Entry(self.master)
        self.reg_username.pack()
        tk.Label(self.master, text="كلمة المرور").pack()
        self.reg_password = tk.Entry(self.master, show="*")
        self.reg_password.pack()
        tk.Button(self.master, text="تسجيل", command=self.register).pack(pady=5)
        tk.Button(self.master, text="العودة", command=self.login_screen).pack()
    def login(self):
        username = self.username_entry.get()
        password = self.password_entry.get()
        c.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password))
        user = c.fetchone()
        if user:
            self.current_user = user
            self.feed_screen()
        else:
            messagebox.showerror("خطأ", "اسم المستخدم أو كلمة المرور خاطئة")
    def register(self):
        username = self.reg_username.get()
        password = self.reg_password.get()
        try:
            c.execute("INSERT INTO users (username, password) VALUES (?, ?)", (username, password))
            conn.commit()
            messagebox.showinfo("نجاح", "تم إنشاء الحساب")
            self.login_screen()
        except sqlite3.IntegrityError:
            messagebox.showerror("خطأ", "اسم المستخدم موجود مسبقًا")
    def feed_screen(self):
        self.clear_screen()
        tk.Label(self.master, text=f"مرحبًا {self.current_user[1]}", font=("Arial", 14)).pack(pady=5)
        tk.Button(self.master, text="نشر صورة جديدة", command=self.new_post).pack(pady=5)
        tk.Button(self.master, text="عرض الملف الشخصي", command=self.profile_screen).pack(pady=5)
        tk.Button(self.master, text="الإشعارات", command=self.view_notifications).pack(pady=5)
        tk.Button(self.master, text="تسجيل الخروج", command=self.logout).pack(pady=5)
        self.display_posts()
    def display_posts(self):
        frame = tk.Frame(self.master)
        frame.pack(fill="both", expand=True)
        canvas = tk.Canvas(frame)
        scrollbar = tk.Scrollbar(frame, orient="vertical", command=canvas.yview)
        scrollable_frame = tk.Frame(canvas)
        scrollable_frame.bind("<Configure>", lambda e: canvas.configure(scrollregion=canvas.bbox("all")))
        canvas.create_window((0, 0), window=scrollable_frame, anchor="nw")
        canvas.configure(yscrollcommand=scrollbar.set)
        canvas.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")
        c.execute("""SELECT posts.id, users.username, posts.caption, posts.image_path, posts.user_id FROM posts JOIN users ON posts.user_id = users.id WHERE posts.user_id IN (SELECT user_id FROM followers WHERE follower_id=?) OR posts.user_id=? ORDER BY posts.timestamp DESC""", (self.current_user[0], self.current_user[0]))
        posts = c.fetchall()
        for post in posts:
            post_id, username, caption, image_path, user_id = post
            tk.Label(scrollable_frame, text=f"{username}: {caption}", font=("Arial", 12, "bold")).pack(pady=5)
            if image_path and os.path.exists(image_path):
                img = Image.open(image_path)
                img = img.resize((300, 300))
                photo = ImageTk.PhotoImage(img)
                label = tk.Label(scrollable_frame, image=photo)
                label.image = photo
                label.pack(pady=5)
            tk.Button(scrollable_frame, text="تعليق", command=lambda pid=post_id: self.add_comment(pid)).pack(pady=2)
            tk.Button(scrollable_frame, text="إعجاب", command=lambda pid=post_id, uid=user_id: self.like_post(pid, uid)).pack(pady=2)
    def new_post(self):
        caption = simpledialog.askstring("نشر صورة", "اكتب تعليق على الصورة:")
        image_path = filedialog.askopenfilename(title="اختر صورة", filetypes=[("Image Files", "*.png *.jpg *.jpeg")])
        if image_path:
            c.execute("INSERT INTO posts (user_id, image_path, caption) VALUES (?, ?, ?)", (self.current_user[0], image_path, caption))
            conn.commit()
            messagebox.showinfo("نجاح", "تم نشر الصورة")
            self.feed_screen()
    def add_comment(self, post_id):
        comment = simpledialog.askstring("تعليق", "اكتب تعليقك:")
        if comment:
            c.execute("INSERT INTO comments (post_id, user_id, content) VALUES (?, ?, ?)", (post_id, self.current_user[0], comment))
            c.execute("SELECT user_id FROM posts WHERE id=?", (post_id,))
            owner_id = c.fetchone()[0]
            if owner_id != self.current_user[0]:
                c.execute("INSERT INTO notifications (user_id, message) VALUES (?, ?)", (owner_id, f"{self.current_user[1]} علق على منشورك"))
            conn.commit()
            messagebox.showinfo("نجاح", "تم إضافة التعليق")
    def like_post(self, post_id, post_owner_id):
        c.execute("SELECT * FROM likes WHERE post_id=? AND user_id=?", (post_id, self.current_user[0]))
        if c.fetchone():
            messagebox.showinfo("معلومة", "لقد أعجبت بهذا المنشور مسبقًا")
            return
        c.execute("INSERT INTO likes (post_id, user_id) VALUES (?, ?)", (post_id, self.current_user[0]))
        if post_owner_id != self.current_user[0]:
            c.execute("INSERT INTO notifications (user_id, message) VALUES (?, ?)", (post_owner_id, f"{self.current_user[1]} أعجب بمنشورك"))
        conn.commit()
        messagebox.showinfo("نجاح", "تم الإعجاب بالمنشور")
    def profile_screen(self):
        self.clear_screen()
        tk.Label(self.master, text=f"الملف الشخصي: {self.current_user[1]}", font=("Arial", 14)).pack(pady=10)
        tk.Button(self.master, text="رفع صورة الملف الشخصي", command=self.upload_profile_pic).pack(pady=5)
        tk.Button(self.master, text="عرض الإشعارات", command=self.view_notifications).pack(pady=5)
        tk.Button(self.master, text="العودة", command=self.feed_screen).pack(pady=5)
    def upload_profile_pic(self):
        image_path = filedialog.askopenfilename(title="اختر صورة", filetypes=[("Image Files", "*.png *.jpg *.jpeg")])
        if image_path:
            c.execute("UPDATE users SET profile_pic=? WHERE id=?", (image_path, self.current_user[0]))
            conn.commit()
            messagebox.showinfo("نجاح", "تم تحديث صورة الملف الشخصي")
            self.profile_screen()
    def view_notifications(self):
        self.clear_screen()
        tk.Label(self.master, text="الإشعارات", font=("Arial", 14)).pack(pady=10)
        c.execute("SELECT message, read FROM notifications WHERE user_id=?", (self.current_user[0],))
        notifications = c.fetchall()
        for notif in notifications:
            message, read = notif
            color = "gray" if read else "black"
            tk.Label(self.master, text=message, fg=color).pack(pady=2)
        c.execute("UPDATE notifications SET read=1 WHERE user_id=?", (self.current_user[0],))
        conn.commit()
        tk.Button(self.master, text="العودة", command=self.feed_screen).pack(pady=5)
    def logout(self):
        self.current_user = None
        self.login_screen()

root = tk.Tk()
root.geometry("400x600")
app = InstagramClone(root)
root.mainloop()
