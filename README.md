from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.textinput import TextInput
from kivy.uix.screenmanager import ScreenManager, Screen, FadeTransition
from kivy.uix.image import AsyncImage
from kivy.uix.switch import Switch
from kivy.uix.scrollview import ScrollView
from kivy.uix.popup import Popup
from kivy.clock import mainthread
from plyer import gps
import time
import math

# Registered User Database
REGISTERED = ["Amrit123", "Suman123", "Sanju123", "Bunu123", "Rajesh123"]

def get_distance(lat1, lon1, lat2, lon2):
    R = 6371
    dlat, dlon = math.radians(lat2-lat1), math.radians(lon2-lon1)
    a = math.sin(dlat/2)**2 + math.cos(math.radians(lat1)) * math.cos(math.radians(lat2)) * math.sin(dlon/2)**2
    return R * (2 * math.atan2(math.sqrt(a), math.sqrt(1-a)))

class RupeeRunnerApp(App):
    def build(self):
        self.sm = ScreenManager(transition=FadeTransition())
        self.sm.add_widget(VerifyScreen(name='verify'))
        self.sm.add_widget(Dashboard(name='dashboard'))
        self.sm.add_widget(SuccessScreen(name='success'))
        self.sm.add_widget(HistoryScreen(name='history'))
        return self.sm

    def show_alert(self, title, message):
        content = BoxLayout(orientation='vertical', padding=10)
        content.add_widget(Label(text=message, halign='center'))
        close_btn = Button(text="OK", size_hint_y=None, height='50dp')
        popup = Popup(title=title, content=content, size_hint=(0.8, 0.4))
        close_btn.bind(on_press=popup.dismiss)
        content.add_widget(close_btn)
        popup.open()

class VerifyScreen(Screen):
    def __init__(self, **kw):
        super().__init__(**kw)
        self.add_widget(AsyncImage(source='https://images.unsplash.com', allow_stretch=True, keep_ratio=False))
        layout = BoxLayout(orientation='vertical', padding=40, spacing=20)
        layout.add_widget(Label(text="RUPEE RUNNER", font_size='36sp', bold=True, color=(1, 0.8, 0, 1)))
        self.id_in = TextInput(hint_text="Enter ID", multiline=False, size_hint_y=None, height='55dp', halign='center')
        layout.add_widget(self.id_in)
        self.err = Label(text="", color=(1, 0, 0, 1), bold=True)
        layout.add_widget(self.err)
        btn = Button(text="VERIFY ID", background_color=(0, 0.7, 0.3, 1), size_hint_y=None, height='65dp', bold=True)
        btn.bind(on_press=self.do_login)
        layout.add_widget(btn)
        self.add_widget(layout)

    def do_login(self, instance):
        if self.id_in.text.strip() in REGISTERED:
            self.manager.current = 'dashboard'
        else:
            self.err.text = "NOT VALID ID"

class Dashboard(Screen):
    def __init__(self, **kw):
        super().__init__(**kw)
        self.total_km = 0.0
        self.earnings = 0
        self.last_lat = self.last_lon = self.last_time = None
        self.add_widget(AsyncImage(source='https://images.unsplash.com', allow_stretch=True, keep_ratio=False))
        
        layout = BoxLayout(orientation='vertical', padding=25, spacing=10)
        self.stats = Label(text="Progress: 0.0 km\nEarnings: ₹0", font_size='30sp', bold=True)
        layout.add_widget(self.stats)

        # GPS Toggle
        gps_row = BoxLayout(size_hint_y=None, height='40dp')
        gps_row.add_widget(Label(text="GPS ANTI-CHEAT:"))
        self.gps_sw = Switch(active=False)
        self.gps_sw.bind(active=self.toggle_gps)
        gps_row.add_widget(self.gps_sw)
        layout.add_widget(gps_row)

        self.manual_in = TextInput(hint_text="Manual KM Entry", input_filter='float', multiline=False, size_hint_y=None, height='45dp', halign='center')
        layout.add_widget(self.manual_in)
        add_btn = Button(text="ADD KM", background_color=(0.1, 0.5, 0.9, 1), size_hint_y=None, height='50dp')
        add_btn.bind(on_press=lambda x: self.update_logic(float(self.manual_in.text or 0)))
        layout.add_widget(add_btn)

        self.withdraw_btn = Button(text="REACH 15KM TARGET", background_color=(0.4, 0.4, 0.4, 1), bold=True, size_hint_y=None, height='65dp')
        self.withdraw_btn.bind(on_press=self.handle_withdraw)
        layout.add_widget(self.withdraw_btn)

        nav = BoxLayout(size_hint_y=None, height='50dp', spacing=10)
        nav.add_widget(Button(text="HISTORY", on_press=lambda x: setattr(self.manager, 'current', 'history')))
        nav.add_widget(Button(text="RESTART", on_press=self.reset, background_color=(0.8, 0, 0, 1)))
        layout.add_widget(nav)
        self.add_widget(layout)

    def toggle_gps(self, instance, value):
        try:
            if value: 
                gps.configure(on_location=self.on_loc)
                gps.start(minTime=1000, minDistance=1)
            else: 
                gps.stop(); self.last_lat = None
        except: 
            App.get_running_app().show_alert("Hardware Error", "GPS not available on this device.")

    @mainthread
    def on_loc(self, **kwargs):
        lat, lon = kwargs.get('lat'), kwargs.get('lon')
        now = time.time()
        if self.last_lat and self.last_time:
            dist = get_distance(self.last_lat, self.last_lon, lat, lon)
            duration = (now - self.last_time) / 3600  # Convert to hours
            speed = dist / duration if duration > 0 else 0
            
            # Anti-Cheat: If speed > 20 km/h, ignore distance
            if speed > 20:
                App.get_running_app().show_alert("CHEEATING DETECTED", "Vehicle detected! Distance not counted.")
            else:
                self.update_logic(dist)
        
        self.last_lat, self.last_lon, self.last_time = lat, lon, now

    def update_logic(self, val):
        self.total_km += val
        self.manual_in.text = ""
        if self.total_km >= 15.0:
            self.earnings = int(self.total_km * 100)
            self.withdraw_btn.text = f"WITHDRAW ₹{self.earnings}"
            self.withdraw_btn.background_color = (0, 0.8, 0.2, 1)
        else:
            self.earnings = 0
            self.withdraw_btn.text = "REACH 15KM TARGET"
            self.withdraw_btn.background_color = (0.4, 0.4, 0.4, 1)
        self.stats.text = f"Progress: {round(self.total_km, 2)} km\nEarnings: ₹{self.earnings}"

    def handle_withdraw(self, instance):
        if self.total_km >= 15.0:
            ts = time.strftime("%b %d, %H:%M")
            self.manager.get_screen('success').amt = f"₹{self.earnings}"
            self.manager.get_screen('history').add_log(f"₹{self.earnings} - {ts}")
            self.manager.current = 'success'
            self.reset(None)

    def reset(self, instance):
        self.total_km = 0.0
        self.update_logic(0)

class SuccessScreen(Screen):
    amt = "₹0"
    def on_enter(self):
        self.clear_widgets()
        layout = BoxLayout(orientation='vertical', padding=50, spacing=20)
        layout.add_widget(Label(text="✔", font_size='100sp', color=(0, 1, 0.4, 1)))
        layout.add_widget(Label(text="WITHDRAWAL SUCCESSFUL", font_size='22sp', bold=True))
        layout.add_widget(Label(text=f"Amount: {self.amt}", font_size='20sp'))
        btn = Button(text="DONE", size_hint_y=None, height='60dp', on_press=lambda x: setattr(self.manager, 'current', 'dashboard'))
        layout.add_widget(btn)
        self.add_widget(layout)

class HistoryScreen(Screen):
    def __init__(self, **kw):
        super().__init__(**kw)
        self.add_widget(AsyncImage(source='https://images.unsplash.com', allow_stretch=True, keep_ratio=False))
        layout = BoxLayout(orientation='vertical', padding=30, spacing=15)
        layout.add_widget(Label(text="HISTORY", font_size='28sp', bold=True, color=(1, 0.9, 0, 1)))
        self.scroll = ScrollView()
        self.box = BoxLayout(orientation='vertical', size_hint_y=None, spacing=10)
        self.box.bind(minimum_height=self.box.setter('height'))
        self.scroll.add_widget(self.box)
        layout.add_widget(self.scroll)
        layout.add_widget(Button(text="BACK", size_hint_y=None, height='50dp', on_press=lambda x: setattr(self.manager, 'current', 'dashboard')))
        self.add_widget(layout)

    def add_log(self, text):
        self.box.add_widget(Label(text=f"• {text}", size_hint_y=None, height='40dp', font_size='18sp'))

if __name__ == "__main__":
    RupeeRunnerApp().run()
    
