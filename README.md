# Dessertify3
import flet as ft

# ----------------------------
# لیست دسرها با دسته‌بندی
# ----------------------------
desserts = [
    {
        "name": "کیک شکلاتی 🍫",
        "category": "کیک",
        "image": "https://images.unsplash.com/photo-1578985545062-69928b1d9587",
        "desc": "کیک شکلاتی نرم و مرطوب با روکش خامه‌ای.",
        "recipe": [
            "آرد – ۲ پیمانه", "شکر – ۱ و نیم پیمانه", "پودر کاکائو – نصف پیمانه",
            "تخم‌مرغ – ۳ عدد", "روغن – نصف پیمانه", "شیر – ۱ پیمانه", "بکینگ پودر – ۲ قاشق چای‌خوری"
        ],
        "steps": [
            "مواد خشک را مخلوط کنید.", "تخم‌مرغ و روغن و شیر را اضافه کنید.",
            "خمیر را در قالب بریزید.", "۳۰ دقیقه در فر ۱۸۰ درجه بپزید."
        ],
    },
    {
        "name": "پاناکوتا 🍓",
        "category": "دسر سرد",
        "image": "https://images.unsplash.com/photo-1589307000270-14ef89b55b28",
        "desc": "دسری ایتالیایی با طعم وانیل و سس توت‌فرنگی.",
        "recipe": [
            "خامه – ۲ پیمانه", "شیر – نصف پیمانه", "شکر – نصف پیمانه",
            "وانیل – ۱ قاشق چای‌خوری", "پودر ژلاتین – ۱ قاشق غذاخوری"
        ],
        "steps": [
            "خامه و شیر را گرم کنید.", "ژلاتین را حل کنید و به مواد اضافه کنید.",
            "در قالب بریزید و ۳ ساعت در یخچال بگذارید."
        ],
    },
    # می‌توانی تمام دسرهای قبلی + دسرهای جدید را اضافه کنی
]

# ----------------------------
# تابع اصلی
# ----------------------------
def main(page: ft.Page):
    page.title = "🍰 دسرهای خوشمزه"
    page.scroll = "auto"
    page.padding = 20
    page.bgcolor = "#fff7f9"
    page.theme_mode = ft.ThemeMode.LIGHT

    # ------------------------
    # ساخت کارت دسر
    # ------------------------
   def make_card(dessert):
        return ft.Card(
            content=ft.Container(
                width=250,
                padding=10,
                content=ft.Column(
                    [
                        ft.Image(src=dessert["image"], width=250, height=150, fit=ft.ImageFit.COVER),
                        ft.Text(dessert["name"], size=18, weight="bold"),
                        ft.Text(dessert["desc"], size=13, color="#555"),
                        ft.ElevatedButton(
                            "مشاهده دستور 🍴",
                            on_click=lambda e: show_recipe(dessert)
                        ),
                    ],
                    spacing=5,
                    horizontal_alignment=ft.CrossAxisAlignment.CENTER,
                ),
            ),
            elevation=3,
        )

    # ------------------------
    # صفحه اصلی
    # ------------------------
   def show_home():
        page.controls.clear()

   title = ft.Text("🍓 دسرهای خوشمزه", size=32, weight="bold", color="#E91E63", text_align="center")

        # کارت‌ها
  cards_row = ft.Row(
            [make_card(d) for d in desserts],
            wrap=True,
            alignment=ft.MainAxisAlignment.CENTER
        )

        # جستجو
   def update_list(query):
            query = query.strip()
            cards_row.controls.clear()
            for d in desserts:
                if query == "" or query in d["name"] or query in d["category"]:
                    cards_row.controls.append(make_card(d))
            page.update()

   search_box = ft.TextField(
            label="جستجوی دسر...",
            prefix=ft.Icon(name="search"),
            width=300,
            on_change=lambda e: update_list(e.control.value)
        )

        # سوئیچ دارک مود
  def toggle_theme(e):
            page.theme_mode = ft.ThemeMode.DARK if page.theme_mode == ft.ThemeMode.LIGHT else ft.ThemeMode.LIGHT
            page.update()

  theme_switch = ft.ElevatedButton("تغییر دارک/لایت", on_click=toggle_theme)

        # نمایش صفحه
   page.add(
           ft.Column(
                [
                    title,
                    ft.Row([search_box, theme_switch], alignment=ft.MainAxisAlignment.CENTER, spacing=20),
                    ft.Divider(height=20, color="#f48fb1"),
                    cards_row,
                ],
                horizontal_alignment=ft.
