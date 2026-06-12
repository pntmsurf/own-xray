<h1 align="center">own-xray</h1>

<p align="center">
  <img src="assets/waifu.webp" alt="waifu" width="100%">
</p>

<p align="center">
  <b>استقرار خودکار VLESS-Reality روی سرور شما. راه‌اندازی سریع، عملکرد بومی سیستم‌عامل و بهینه‌سازی خودکار سرعت شبکه.</b>
</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README.ru.md">🇷🇺 Русский</a> |
  <a href="README.zh.md">🇨🇳 简体中文</a> |
  <a href="README.fa.md">🇮🇷 فارسی</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-Automation-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/Xray--core-VLESS--Reality-00599C?style=for-the-badge&logo=v2ray&logoColor=white" alt="Xray-core">
  <img src="https://img.shields.io/badge/OS-Ubuntu%20%7C%20Debian-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="OS">
</p>

---

این پلی‌بوک Ansible فرآیند نصب و پیکربندی Xray را به طور کامل مستقیماً روی سیستم‌عامل سرور خودکار می‌کند. این اسکریپت با حذف نیاز به تولید دستی کلیدهای Reality، پیکربندی فایروال و مطالعه راهنماهای طولانی، عملکرد بسیار سریع را بدون سربار کانتینرها ارائه می‌دهد.

## 🛠 معماری و ساختار پروژه

```mermaid
flowchart TD
    subgraph LocalMachine["سیستم محلی (کاربر)"]
        AnsibleClient["Ansible"]
        VPNClient["VPN کلاینت (Hiddify/Happ/V2RayTun)"]
    end

    subgraph TargetVPS["سرور مقصد (VPS)"]
        subgraph KernelSpace["هسته لینوکس (Kernel Space)"]
            BBR["بهینه‌سازی BBR / TCP"]
            Firewall["UFW فایروال (فقط پورت‌های ۲۲ و ۴۴۳ باز هستند)"]
        end

        subgraph HostOS["سیستم‌عامل میزبان"]
            XrayService["سرویس Xray (systemd)"]
            Config["تنظیمات Xray (UUID, کلیدهای Reality)"]
        end
    end

    AnsibleClient -->|۱. نصب و استقرار با SSH| XrayService
    AnsibleClient -->|۲. تنظیم فایروال| Firewall
    AnsibleClient -->|۳. فعالسازی| BBR
    XrayService -->|Reading Config| Config
    VPNClient ==>|۴. اتصال رمزگذاری شده VLESS روی پورت ۴۴۳| XrayService
```

---

## ⚡ بهینه‌سازی‌ها و ویژگی‌ها

> [!TIP]
> ### 🔒 پروتکل VLESS + Reality (شبیه‌سازی TLS 1.3)
> دور زدن فیلترینگ و پروتکل‌های شناسایی DPI با شبیه‌سازی ترافیک امن وب‌گردی استاندارد بدون نیاز به خرید دامنه.

> [!NOTE]
> ### 🚀 عملکرد بومی و محلی
> نصب مستقیم روی سیستم‌عامل تحت لایه‌ی `systemd` (بدون داکر) باعث صرفه‌جویی شدید در مصرف رم و پردازنده شده و حداقل پینگ ارتباطی را ممکن می‌سازد.

> [!IMPORTANT]
> ### 📈 بهینه‌سازی شبکه (BBR & TCP Tuning)
> فعالسازی خودکار کنترل احتقان BBR در هسته لینوکس، بهینه‌سازی پنجره بافرهای TCP و افزایش محدودیت `nofile` برای تضمین پایداری لینک در ترافیک بالا.

> [!WARNING]
> ### 🛡️ مقابله با مسدودسازی آی‌پی (DPI Anti-Probing)
> مسدودسازی پیش‌فرض درخواست‌های خروجی سرور به دامنه‌های دولتی، دامنه‌های `.ru`/`.su` و رنج‌های آی‌پی روسی. این کار از تحلیل رفتار سرور شما توسط فیلترینگ در زمان بازدید سایت‌های محلی جلوگیری می‌کند.

<details>
<summary>📦 <b>مشاهده سایر ویژگی‌ها (جهت باز کردن کلیک کنید)</b></summary>

* **پایداری تنظیمات**: تولید خودکار جفت کلیدهای اختصاصی و UUID کلاینت در اولین اجرا، در حالی که در دفعات بعدی اجرا مقادیر قبلی بدون تغییر باقی می‌مانند.
* **تنظیمات فایروال**: پیکربندی UFW به شکلی که تمامی پورت‌های سرور بجز SSH و پورت اتصال Xray مسدود باشند.
</details>

---

## 📖 پیش‌نیازها

| بخش | نیازمند |
| :--- | :--- |
| **سیستم محلی شما** | نصب بودن برنامه Ansible. |
| **سرور (VPS)** | یک سیستم‌عامل تمیز **Ubuntu** (نسخه‌های 20.04 / 22.04 / 24.04) یا **Debian** به همراه IP عمومی IPv4. |

---

## 🚀 راه‌اندازی سریع در ۲ گام

### گام ۱. تنظیم دسترسی بدون رمز عبور با کلید SSH
انسیبل برای مدیریت سرور نیاز به دسترسی کلید SSH دارد. کلید عمومی خود را کپی کنید:

```bash
ssh-copy-id root@IP_SERVER_شما
```
> [!TIP]
> اگر پورت SSH سرور شما غیر از پورت پیش‌فرض ۲۲ است (مثلاً `2222`)، دستور را اینگونه بنویسید: `ssh-copy-id -p 2222 root@IP_SERVER_شما`.

### گام ۲. استقرار و نصب پروکسی
دستور زیر را در سیستم خود اجرا کنید:

```bash
ansible-playbook -i "IP_SERVER_شما," install.yaml
```
> [!IMPORTANT]
> **حتماً به علامت کاما (ویرگول انگلیسی `,`)** در انتهای آدرس آی‌پی دقت کنید. وجود کاما به انسیبل اعلام می‌کند که هدف یک آدرس مستقیم است و نیازی به تعریف فایل اینونتوری نیست.

پس از پایان فرآیند، لینک اتصال `vless://` تولید شده را از ترمینال کپی کنید.

---

## ⚙️ تنظیمات پیشرفته (اختیاری)

شما می‌توانید با استفاده از پارامتر `-e` مقادیر پیش‌فرض را تغییر دهید.

| متغیر | مقدار پیش‌فرض | توضیحات |
| :--- | :--- | :--- |
| `xray_network_type` | `xhttp` | نوع پروتکل انتقال ترافیک. پروتکل مدرن و پنهان `xhttp` یا پروتکل سنتی `tcp` (Vision). |
| `reality_server_name` | `dl.google.com` | دامنه صوری جهت شبیه‌سازی (SNI) که باید از TLS 1.3 پشتیبانی کند. |
| `ansible_port` | `22` | پورت SSH اختصاصی سرور شما. |
| `xray_port` | `443` | پورتی که برنامه Xray به آن گوش می‌دهد. |

### مثال استفاده از متغیرها:
```bash
ansible-playbook -i "IP_SERVER_شما," install.yaml \
  -e "xray_network_type=tcp" \
  -e "reality_server_name=microsoft.com" \
  -e "reality_dest=microsoft.com:443"
```

> [!WARNING]
> **نکته امنیتی بسیار حیاتی Reality**: برای مقابله با مسدودسازی سرورها بر اساس ASN، شدیداً توصیه می‌شود که دامنه صوری انتخاب شده (SNI) بر روی همان شرکت هاستینگی میزبانی شده باشد که سرور شما از آن تهیه شده است. برای مثال اگر سرور شما متعلق به Hetzner است، دامنه‌ای را انتخاب کنید که روی Hetzner قرار دارد. در غیر این صورت فیلترینگ مغایرت SNI با آی‌پی مقصد را تشخیص داده و سرور مسدود خواهد شد.

---

## 📱 کلاینت‌های پیشنهادی جهت اتصال

لینک `vless://` تولید شده را کپی کرده و به راحتی در کلاینت‌های زیر وارد کنید:

| کلاینت | پلتفرم‌های پشتیبانی شده | توضیحات |
| :--- | :--- | :--- |
| **[Hiddify](https://github.com/hiddify/hiddify-next)** | Android, iOS, Windows, macOS, Linux | کلاینت چندسکویی بسیار زیبا، مدرن و همه‌کاره. |
| **[V2RayTun](https://github.com/ZiGZaG-2012/V2RayTun)** | Android, iOS | کلاینت سبک، سریع و پایدار. |
| **[Happ](https://apps.apple.com/app/id1659618069)** | iOS, macOS | کلاینت بومی بسیار پرسرعت مخصوص دستگاه‌های شرکت اپل. |
| **[sing-box](https://sing-box.sagernet.org/)** / **[Nekobox](https://github.com/MatsuriDayo/nekoray)** | تمامی پلتفرم‌ها | مناسب برای کاربران حرفه‌ای که به تنظیمات دقیق نیاز دارند. |


