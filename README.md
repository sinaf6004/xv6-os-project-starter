# پروژه پایانی سیستم‌های عامل — xv6/RISC-V

**موضوع:** مدیریت حافظه‌ی مجازی مبتنی بر تقاضا — تخصیص Lazy و Copy-on-Write (COW) در `xv6/RISC-V`  
**دانشگاه:** دانشگاه علم و صنعت ایران  
**اساتید:** دکتر انتظاری ملکی — دکتر وحید ازهری  
**طراحان:** رامین کلانتری — سینا فلاحی

---

## وضعیت نسخه‌ی پایه (`baseline`)

این مخزن **نقطه‌ی شروع رسمی پروژه** است و بر پایه‌ی کامیت `c4de4b0285e1c8e5348bdd31f597fe958f37b912` از مخزن رسمی [`mit-pdos/xv6-riscv`](https://github.com/mit-pdos/xv6-riscv) (دقیقاً پیش از اضافه شدن Lazy Allocation رسمی MIT در کامیت `9ef6407`) ساخته شده است.

هیچ‌کدام از قابلیت‌های اصلی پروژه در این نسخه پیاده‌سازی **نشده‌اند**:
- Lazy Heap Allocation
- Copy-on-Write (`fork` و page fault handler)
- Reference Counting صفحات فیزیکی
- فراخوانی سیستمی پایش حافظه (`getmeminfo`)

### اصلاحات زیرساختی اعمال‌شده روی `c4de4b0`

برای جلوگیری از خطاهای نامرتبط با موضوع پروژه و سازگاری با ابزارهای جدید، فقط ۴ اصلاح زیر روی تگ `baseline` (`1a4cf51`) اعمال شده است:

| اصلاح | فایل‌ها | دلیل |
| --- | --- | --- |
| `9c2419f` | `kernel/spinlock.c`, `kernel/printf.c`, `kernel/uart.c` | رفع race condition در `push_off()` (خاموش کردن وقفه پیش از خواندن `mycpu()`) در اجرای چندهسته‌ای و ایمن‌سازی چاپ `panic` |
| `c6a6eaa` | `user/printf.c` | تغییر `uint x` به `unsigned long long x` در `printint()` برای چاپ صحیح مقادیر `uint64` بدون truncate شدن |
| `4689d66` | `kernel/pipe.c` | رفع باگ `piperead()` هنگام شکست `copyout()` روی حافظه‌ی lazy/نامعتبر/COW (برگرداندن `-1` به‌جای `0` در خطای بایت اول و جلوگیری از مصرف اشتباه بایت) |
| `Makefile` | `Makefile` | افزودن `-march=rv64gc -mabi=lp64d` به `CFLAGS` و `ASFLAGS` برای سازگاری با کامپایلرهای جدید (مثل GCC 15 / Ubuntu 26.04) و جایگزینی `bc` با `awk` در `check-qemu-version` |

> جزئیات کوتاه این نسخه در [`PROJECT_SETUP.md`](./PROJECT_SETUP.md) نیز ثبت شده است. فایل `README` اصلی `xv6` بدون تغییر نگه داشته شده تا `fs.img` دست‌نخورده بماند.

---

## پیش‌نیازها

- ابزارهای متقاطع RISC-V (`gcc`, `ld`, `objdump`, `objcopy`): یکی از پکیج‌های `riscv64-unknown-elf-*`، `riscv64-linux-gnu-*` یا `riscv64-elf-*`
- **QEMU نسخه‌ی ۷.۲ یا بالاتر** (`qemu-system-riscv64`)
- ابزارهای معمول ساخت: `make`, `git`, `perl`, `awk`

بررسی نصب ابزارها:

```bash
qemu-system-riscv64 --version
riscv64-linux-gnu-gcc --version   # یا riscv64-unknown-elf-gcc
```

---

## دریافت و راه‌اندازی

```bash
git clone https://github.com/sinaf6004/xv6-os-project-starter.git
cd xv6-os-project-starter
git switch -c os-project baseline
make qemu
```

برای خروج از QEMU کلیدهای **`Ctrl+A`** و سپس **`X`** را بزنید.

### گزینه‌های مفید ساخت و اجرا

```bash
# اجرای تک‌هسته‌ای برای دیباگ یا مقایسه
CPUS=1 make qemu

# اجرای پیش‌فرض چندهسته‌ای (CPUS := 3)
make qemu

# پاک‌سازی کامل و بیلد مجدد
make clean && make qemu
```

### نگه‌داشتن نسخه‌ی پایه جداگانه (برای بنچمارک و مقایسه)

```bash
git worktree add ../xv6-baseline baseline
```

با این دستور یک پوشه‌ی مجزا در کنار پروژه روی همان تگ `baseline` خواهید داشت که می‌توانید بدون به‌هم ریختن کد اصلی، آزمون‌های مقایسه‌ای را روی آن اجرا کنید.

---

## اجرای آزمون‌ها

در پوسته‌ی `xv6`:

```bash
$ forktest        # آزمون سریع fork
$ usertests -q    # مجموعه‌ی سریع آزمون‌های پایه
$ usertests       # مجموعه‌ی کامل آزمون‌های پایه (سریع + کند)
```

> **وضعیت تأیید‌شده‌ی نسخه‌ی `baseline`:** روی `GCC 15.2.0` و `QEMU 10.2.1`، بیلد تمیز با exit code `0` انجام شده، `forktest` روی `CPUS=1` و کل مجموعه‌ی `usertests` روی `CPUS=3` با نتیجه‌ی **`ALL TESTS PASSED`** اجرا شده‌اند.

---

## فایل‌های پیشنهادی برای مطالعه

برای شروع پیاده‌سازی، مطالعه‌ی فایل‌ها و توابع زیر پیشنهاد می‌شود:

- **مدیریت `heap` و فراخوانی‌های سیستمی:** `sys_sbrk` (`kernel/sysproc.c`)، `growproc` (`kernel/proc.c`)، `kernel/syscall.h`، `kernel/syscall.c`، `kernel/proc.h`
- **حافظه‌ی مجازی و نگاشت‌ها:** `uvmalloc`، `uvmdealloc`، `uvmunmap`، `uvmfree`، `uvmcopy`، `uvmclear`، `walkaddr`، `copyin`، `copyout`، `copyinstr` (`kernel/vm.c`)
- **مدیریت خطای صفحه (Page Fault):** `usertrap` (`kernel/trap.c`)، `kernel/riscv.h`
- **چرخه‌ی عمر پردازه:** `fork`، `freeproc`، `proc_freepagetable` (`kernel/proc.c`)، `exec` (`kernel/exec.c`)
- **تخصیص‌دهنده‌ی حافظه‌ی فیزیکی:** `kinit`، `kalloc`، `kfree` (`kernel/kalloc.c`)

---

## نکات تحویل (به‌روزرسانی README توسط دانشجو)

پیش از تحویل نهایی پروژه، این بخش را در گزارش یا README خود تکمیل کنید:
- شناسه‌ی کامیت `baseline` و شناسه‌ی کامیت تحویلی
- نسخه‌ی دقیق `gcc`، `binutils`، `qemu` و سیستم‌عامل محیط آزمایش
- تعداد هسته‌ها (`CPUS`) و اندازه‌ی حافظه‌ی ماشین مجازی
- دستورات ساخت، نام برنامه‌های تست اضافه‌شده و نتیجه‌ی مورد انتظار هر آزمون
- اگر برای اندازه‌گیری روی نسخه‌ی `baseline` تغییری اعمال کرده‌اید، دقیقاً آن تغییرات و روش بازتولیدشان
