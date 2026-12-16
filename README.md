# Fortnitehack
import tkinter as tk
from tkinter import ttk
import threading, time, math
import pymem
from pynput import keyboard as kb
from pynput.mouse import Controller as MouseController, Button
from pynput.keyboard import Controller as KeyController

class Config:
    aimbot = True
    esp = True
    headshot_only = True
    spinbot = False
    edit_macro = False
    fov = 120
    smooth = 5.0
    spin_speed = 8
    spin_delay = 0.008
    edit_sequence_delay = 0.03

cfg = Config()

class Offsets:
    UWORLD            = 0x0A000000
    GAME_INSTANCE     = 0x1D8
    LOCAL_PLAYERS     = 0x38
    PLAYER_CONTROLLER = 0x30
    PLAYER_STATE      = 0x2A0
    LOCAL_PAWN        = 0x318
    CAMERA_MANAGER    = 0x330
    CAMERA_CACHE      = 0x1AE0
    POV               = 0x10
    TEAM_INDEX        = 0x10C0
    ROOT_COMPONENT    = 0x190
    COMPONENT_TO_WORLD= 0x250
    LOCATION          = 0x120
    PLAYER_ARRAY      = 0x2D8
    GAME_STATE        = 0x1B8

class MemoryReader:
    def __init__(self, process_name="FortniteClient-Win64-Shipping.exe"):
        self.pm = None
        self.base = 0
        self.connected = False
        try:
            self.pm = pymem.Pymem(process_name)
            self.base = self.pm.base_address
            self.connected = True
        except Exception as e:
            print(f"[MEM] {e}")

    def read_ptr(self, a):
        try: return self.pm.read_ulonglong(a)
        except: return 0
    def read_int(self, a):
        try: return self.pm.read_int(a)
        except: return 0
    def read_float(self, a):
        try: return self.pm.read_float(a)
        except: return 0.0
    def read_vec3(self, a):
        try: return (self.pm.read_float(a), self.pm.read_float(a+4), self.pm.read_float(a+8))
        except: return (0.0, 0.0, 0.0)

    def get_u_world(self):
        return self.read_ptr(self.base + Offsets.UWORLD)
    def get_game_instance(self):
        uw = self.get_u_world()
        return self.read_ptr(uw + Offsets.GAME_INSTANCE) if uw else 0
    def get_local_player(self):
        gi = self.get_game_instance()
        if not gi: return 0
        arr = self.read_ptr(gi + Offsets.LOCAL_PLAYERS)
        return self.read_ptr(arr) if arr else 0
    def get_player_controller(self):
        lp = self.get_local_player()
        return self.read_ptr(lp + Offsets.PLAYER_CONTROLLER) if lp else 0
    def get_local_pawn(self):
        pc = self.get_player_controller()
        return self.read_ptr(pc + Offsets.LOCAL_PAWN) if pc else 0
    def get_camera_location(self):
        pc = self.get_player_controller()
        if not pc: return (0.0,0.0,0.0)
        cm = self.read_ptr(pc + Offsets.CAMERA_MANAGER)
        if not cm: return (0.0,0.0,0.0)
        cc = self.read_ptr(cm + Offsets.CAMERA_CACHE)
        if not cc: return (0.0,0.0,0.0)
        return self.read_vec3(cc + Offsets.POV)
    def get_camera_rotation(self):
        pc = self.get_player_controller()
        if not pc: return (0.0,0.0,0.0)
        cm = self.read_ptr(pc + Offsets.CAMERA_MANAGER)
        if not cm: return (0.0,0.0,0.0)
        cc = self.read_ptr(cm + Offsets.CAMERA_CACHE)
        if not cc: return (0.0,0.0,0.0)
        p = cc + Offsets.POV
        return (self.read_float(p+0x0C), self.read_float(p+0x10), self.read_float(p+0x14))
    def get_players(self):
        out = []
        gi = self.get_game_instance()
        if not gi: return out
        gs = self.read_ptr(gi + Offsets.GAME_STATE)
        if not gs: return out
        arr = self.read_ptr(gs + Offsets.PLAYER_ARRAY)
        if not arr: return out
        for i in range(100):
            ps = self.read_ptr(arr + i * 8)
            if not ps or ps < 0x10000000: continue
            pawn = self.read_ptr(ps + Offsets.LOCAL_PAWN)
            if not pawn: continue
            root = self.read_ptr(pawn + Offsets.ROOT_COMPONENT)
            if not root: continue
            cw = self.read_ptr(root + Offsets.COMPONENT_TO_WORLD)
            if not cw: continue
            loc = self.read_vec3(cw + Offsets.LOCATION)
            team = self.read_int(ps + Offsets.TEAM_INDEX)
            head = (loc[0], loc[1], loc[2] + 75.0)
            out.append((ps, loc, head, team))
        return out
    def get_local_team(self):
        pc = self.get_player_controller()
        if not pc: return -1
        ps = self.read_ptr(pc + Offsets.PLAYER_STATE)
        if not ps: return -1
        return self.read_int(ps + Offsets.TEAM_INDEX)

def world_to_screen(wp, cp, cr, sw, sh, fov=80.0):
    dx, dy, dz = wp[0]-cp[0], wp[1]-cp[1], wp[2]-cp[2]
    pitch, yaw, roll = cr
    pitch = -pitch
    cy, sy = math.cos(yaw), math.sin(yaw)
    rx = dx*cy - dy*sy
    ry = dx*sy + dy*cy
    rz = dz
    cpch, sp = math.cos(pitch), math.sin(pitch)
    ry2 = ry*cpch - rz*sp
    rz2 = ry*sp + rz*cpch
    if ry2 <= 0.1: return None
    f = (sw/2) / math.tan(math.radians(fov/2))
    return (sw/2 + (rx/ry2)*f, sh/2 - (rz2/ry2)*f, ry2)

class Aimbot:
    def __init__(self, mem):
        self.mem = mem
        self.mouse = MouseController()
        self.firing = False
        self.lock = threading.Lock()
    def _pick(self, cp, cr, sw, sh):
        players = self.mem.get_players()
        lt = self.mem.get_local_team()
        best, bd = None, cfg.fov
        for (_, loc, head, team) in players:
            if team == lt: continue
            tgt = head if cfg.headshot_only else loc
            p = world_to_screen(tgt, cp, cr, sw, sh)
            if not p: continue
            sx, sy, depth = p
            d = ((sx-sw/2)**2 + (sy-sh/2)**2)**0.5
            if d < bd: bd, best = d, (sx, sy)
        return best
    def run(self):
        while True:
            if cfg.aimbot and self.firing and self.mem.connected:
                try:
                    cp = self.mem.get_camera_location()
                    cr = self.mem.get_camera_rotation()
                    t = self._pick(cp, cr, 1920, 1080)
                    if t:
                        sx, sy = t
                        with self.lock:
                            self.mouse.move((sx-960)/cfg.smooth, (sy-540)/cfg.smooth)
                except: pass
            time.sleep(0.006)

class Spinbot:
    def __init__(self, ab):
        self.ab = ab
        self.spinning = False
    def run(self):
        while True:
            if cfg.spinbot and self.spinning:
                with self.ab.lock:
                    self.ab.mouse.move(cfg.spin_speed, 0)
                time.sleep(cfg.spin_delay)
            else:
                time.sleep(0.05)

class EditMacro:
    def __init__(self):
        self.keys = KeyController()
        self.mouse = MouseController()
        self.active = False
    def _press(self, k, d=0.015):
        self.keys.press(k); time.sleep(d)
        self.keys.release(k); time.sleep(d)
    def do(self):
        self._press('g')
        time.sleep(cfg.edit_sequence_delay)
        self.mouse.press(Button.left)
        for _ in range(3):
            self.mouse.move(0, 12); time.sleep(0.008)
        self.mouse.release(Button.left)
        time.sleep(cfg.edit_sequence_delay)
        self._press('g')
    def run(self):
        while True:
            if cfg.edit_macro and self.active:
                try: self.do()
                except: pass
                self.active = False
            time.sleep(0.01)

class ESPOverlay:
    def __init__(self, root, mem):
        self.mem = mem
        self.root = root
        self.win = tk.Toplevel(root)
        self.win.attributes('-topmost', True)
        self.win.overrideredirect(True)
        self.win.configure(bg='black')
        self.win.attributes('-transparentcolor', 'black')
        self.sw = self.win.winfo_screenwidth()
        self.sh = self.win.winfo_screenheight()
        self.win.geometry(f"{self.sw}x{self.sh}+0+0")
        self.canvas = tk.Canvas(self.win, bg='black', highlightthickness=0)
        self.canvas.pack(fill=tk.BOTH, expand=True)
    def update(self):
        self.canvas.delete("all")
        if cfg.esp and self.mem.connected:
            try:
                cp = self.mem.get_camera_location()
                cr = self.mem.get_camera_rotation()
                lt = self.mem.get_local_team()
                for (_, loc, head, team) in self.mem.get_players():
                    if team == lt: continue
                    f = world_to_screen(loc, cp, cr, self.sw, self.sh)
                    t = world_to_screen(head, cp, cr, self.sw, self.sh)
                    if not f or not t: continue
                    fx, fy, depth = f; tx, ty, _ = t
                    if depth < 10 or depth > 20000: continue
                    bh = fy - ty; bw = bh * 0.45
                    self.canvas.create_rectangle(fx-bw/2, ty, fx+bw/2, fy, outline="#00ff9d", width=2)
                    self.canvas.create_oval(tx-6, ty-6, tx+6, ty+6, outline="#ff4d6d", width=2)
                    self.canvas.create_line(self.sw/2, 0, fx, ty, fill="#00ff9d")
                    self.canvas.create_text(fx, fy+12, text=f"{int(depth/100)}m", fill="#00ff9d", font=("Consolas",8,"bold"))
            except: pass
        self.root.after(16, self.update)

class HackMenu:
    def __init__(self, root):
        self.root = root
        root.title("FN HACK v2.0")
        root.geometry("380x560")
        root.configure(bg="#0a0a14")
        root.attributes('-topmost', True)
        root.overrideredirect(True)
        title = tk.Frame(root, bg="#141428", height=32); title.pack(fill=tk.X)
        tk.Label(title, text="FN HACK v2.0", bg="#141428", fg="#00ff9d", font=("Consolas",11,"bold")).pack(side=tk.LEFT, padx=10)
        tk.Button(title, text="X", bg="#141428", fg="#ff4d6d", bd=0, command=root.destroy, font=("Consolas",10,"bold")).pack(side=tk.RIGHT, padx=5)
        title.bind("<Button-1>", lambda e: (setattr(self,'x',e.x), setattr(self,'y',e.y)))
        title.bind("<B1-Motion>", lambda e: root.geometry(f"+{root.winfo_x()+e.x-self.x}+{root.winfo_y()+e.y-self.y}"))
        body = tk.Frame(root, bg="#0a0a14"); body.pack(fill=tk.BOTH, expand=True, padx=15, pady=10)
        tk.Label(body, text="-- TOGGLES --", bg="#0a0a14", fg="#5555aa", font=("Consolas",9,"bold")).pack(pady=(0,6))
        self.b_ab = self._tog(body, "AIMBOT", cfg.aimbot, self.t_ab)
        self.b_esp = self._tog(body, "ESP", cfg.esp, self.t_esp)
        self.b_hd = self._tog(body, "HEADSHOT ONLY", cfg.headshot_only, self.t_hd)
        self.b_sp = self._tog(body, "SPINBOT", cfg.spinbot, self.t_sp)
        self.b_ed = self._tog(body, "EDIT MACRO", cfg.edit_macro, self.t_ed)
        tk.Label(body, text="-- SETTINGS --", bg="#0a0a14", fg="#5555aa", font=("Consolas",9,"bold")).pack(pady=(12,6))
        self.lfov = tk.Label(body, text=f"FOV: {cfg.fov}", bg="#0a0a14", fg="#00ff9d", font=("Consolas",9)); self.lfov.pack(anchor="w")
        ttk.Scale(body, from_=40, to=400, orient="horizontal", value=cfg.fov, command=lambda v: self._sfov(v)).pack(fill=tk.X, pady=(0,8))
        self.lsm = tk.Label(body, text=f"SMOOTH: {cfg.smooth}", bg="#0a0a14", fg="#00ff9d", font=("Consolas",9)); self.lsm.pack(anchor="w")
        ttk.Scale(body, from_=1, to=20, orient="horizontal", value=cfg.smooth, command=lambda v: self._ssm(v)).pack(fill=tk.X, pady=(0,8))
        self.lsp = tk.Label(body, text=f"SPIN: {cfg.spin_speed}", bg="#0a0a14", fg="#00ff9d", font=("Consolas",9)); self.lsp.pack(anchor="w")
        ttk.Scale(body, from_=1, to=30, orient="horizontal", value=cfg.spin_speed, command=lambda v: self._ssp(v)).pack(fill=tk.X, pady=(0,8))
        tk.Label(body, text="F1=Fire F2=Menu F3=AB F4=ESP F5=Head\nF6=Edit F7=Spin", bg="#0a0a14", fg="#444466", font=("Consolas",7)).pack(pady=(6,4))
        self.status = tk.Label(body, text="DISCONNECTED", bg="#0a0a14", fg="#ff4d6d", font=("Consolas",8,"bold")); self.status.pack()
        self.visible = True; self.x = self.y = 0
    def _tog(self, p, t, s, c):
        b = tk.Button(p, text=t, bg="#141428" if s else "#1a1a30", fg="#00ff9d" if s else "#555577", bd=0, height=2, font=("Consolas",10,"bold"), command=c)
        b.pack(fill=tk.X, pady=3); return b
    def _rf(self, b, t, s):
        b.config(text=t, bg="#141428" if s else "#1a1a30", fg="#00ff9d" if s else "#555577")
    def t_ab(self): cfg.aimbot = not cfg.aimbot; self._rf(self.b_ab,"AIMBOT",cfg.aimbot)
    def t_esp(self): cfg.esp = not cfg.esp; self._rf(self.b_esp,"ESP",cfg.esp)
    def t_hd(self): cfg.headshot_only = not cfg.headshot_only; self._rf(self.b_hd,"HEADSHOT ONLY",cfg.headshot_only)
    def t_sp(self):
        cfg.spinbot = not cfg.spinbot; self._rf(self.b_sp,"SPINBOT",cfg.spinbot)
        spinbot.spinning = cfg.spinbot
    def t_ed(self):
        cfg.edit_macro = not cfg.edit_macro; self._rf(self.b_ed,"EDIT MACRO",cfg.edit_macro)
        if cfg.edit_macro: edit_macro.active = True
    def _sfov(self, v): cfg.fov = int(v); self.lfov.config(text=f"FOV: {cfg.fov}")
    def _ssm(self, v): cfg.smooth = round(float(v),1); self.lsm.config(text=f"SMOOTH: {cfg.smooth}")
    def _ssp(self, v): cfg.spin_speed = int(v); self.lsp.config(text=f"SPIN: {cfg.spin_speed}")
    def connected(self, ok):
        self.status.config(text="CONNECTED" if ok else "DISCONNECTED", fg="#00ff9d" if ok else "#ff4d6d")

def hotkeys(menu, ab, em):
    def press(k):
        try: c = k.char.lower() if k.char else ''
        except: c = str(k).split('.')[-1].lower()
        if c == 'f1': ab.firing = True
        elif c == 'f2':
            if menu.visible: menu.root.withdraw(); esp.win.withdraw()
            else: menu.root.deiconify(); esp.win.deiconify()
            menu.visible = not menu.visible
        elif c == 'f3': menu.t_ab()
        elif c == 'f4': menu.t_esp()
        elif c == 'f5': menu.t_hd()
        elif c == 'f6': em.active = True
        elif c == 'f7': menu.t_sp()
    def rel(k):
        try: c = k.char.lower() if k.char else ''
        except: c = str(k).split('.')[-1].lower()
        if c == 'f1': ab.firing = False
    with kb.Listener(on_press=press, on_release=rel) as l: l.join()

if __name__ == "__main__":
    root = tk.Tk()
    menu = HackMenu(root)
    mem = MemoryReader()
    ab = Aimbot(mem)
    spinbot = Spinbot(ab)
    edit_macro = EditMacro()
    esp = ESPOverlay(root, mem)
    menu.connected(mem.connected)
    threading.Thread(target=ab.run, daemon=True).start()
    threading.Thread(target=spinbot.run, daemon=True).start()
    threading.Thread(target=edit_macro.run, daemon=True).start()
    threading.Thread(target=hotkeys, args=(menu, ab, edit_macro), daemon=True).start()
    esp.update()
    root.mainloop()
