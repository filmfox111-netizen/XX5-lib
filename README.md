# xxx5.py

import copy  # Используется для безопасного возврата буфера

class XXX5:
    def __init__(self, w=80, h=25):
        self.w = w
        self.h = h
        self.x = 0
        self.y = 0
        self.s = [[" "]*w for _ in range(h)]
        self.b = []

    def cls(self):
        for j in range(self.h):
            for i in range(self.w):
                self.s[j][i] = " "
        self.x = 0
        self.y = 0

    def put(self, ch):
        if ch == "\n":
            self.x = 0
            self.y += 1
        else:
            if self.x >= self.w:
                self.x = 0
                self.y += 1
            if self.y >= self.h:
                self.scroll()
                self.y = self.h - 1
            self.s[self.y][self.x] = ch
            self.x += 1

    def puts(self, line):
        for c in line:
            self.put(c)

    def scroll(self):
        self.s.pop(0)
        self.s.append([" "] * self.w)

    def render(self):
        self.b = ["".join(r) for r in self.s]

    def get(self):
        return copy.deepcopy(self.b)

    def box(self, t=""):
        l = len(t) + 2
        a = ["+"] + ["-"]*l + ["+"]
        b = ["|"] + [" "] + list(t) + [" "] + ["|"]
        c = ["+"] + ["-"]*l + ["+"]
        self.puts(a)
        self.put("\n")
        self.puts(b)
        self.put("\n")
        self.puts(c)
        self.put("\n")
