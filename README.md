# pip install python-telegram-bot sympy google-genai
import os
from sympy import symbols, Eq, solve, diff, integrate, limit, simplify, expand, factor, latex, pretty
from sympy.parsing.sympy_parser import (parse_expr, standard_transformations,
                                        implicit_multiplication_application, convert_xor)
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, filters, ContextTypes

TOKEN = os.getenv("BOT_TOKEN")  # @BotFather bergan token
x, y, z = symbols("x y z")
T = standard_transformations + (implicit_multiplication_application, convert_xor)
BAD = ("__", "import", "exec", "eval", "open", "os.", "sys")


def P(s: str):
    if any(b in s for b in BAD):
        raise ValueError("Ruxsat etilmagan ifoda")
    return parse_expr(s, transformations=T, local_dict={"x": x, "y": y, "z": z})


def do_solve(s):
    if "=" in s:
        a, b = s.split("=", 1)
        return solve(Eq(P(a), P(b)))
    return solve(P(s))


def do_limit(s):
    f, pt = s.split(",")
    return limit(P(f), x, P(pt))


OPS = {
    "solve": (do_solve, "Tenglama: /solve x^2-5x+6=0"),
    "diff": (lambda s: diff(P(s), x), "Hosila: /diff x^3*sin(x)"),
    "integrate": (lambda s: integrate(P(s), x), "Integral: /integrate x*e^x"),
    "limit": (do_limit, "Limit: /limit sin(x)/x, 0"),
    "simplify": (lambda s: simplify(P(s)), "Soddalashtirish: /simplify (x^2-1)/(x-1)"),
    "expand": (lambda s: expand(P(s)), "Ochish: /expand (x+1)^3"),
    "factor": (lambda s: factor(P(s)), "Ko'paytuvchilarga: /factor x^2-9"),
}


async def start(update: Update, ctx: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Matematika bot.\n\n" + "\n".join(h for _, h in OPS.values())
                                    + "\n\nYoki oddiy ifoda yozing: 2+3*4")


def make_handler(name):
    fn, hint = OPS[name]

    async def h(update: Update, ctx: ContextTypes.DEFAULT_TYPE):
        arg = " ".join(ctx.args)
        if not arg:
            return await update.message.reply_text(hint)
        try:
            res = fn(arg)
            await update.message.reply_text(f"{pretty(res)}\n\nLaTeX: {latex(res)}")
        except Exception as e:
            await update.message.reply_text(f"Xato: {e}")
    return h


async def plain(update: Update, ctx: ContextTypes.DEFAULT_TYPE):
    try:
        await update.message.reply_text(str(P(update.message.text).evalf()))
    except Exception as e:
        await update.message.reply_text(f"Xato: {e}")



from google import genai
from google.genai import types

client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
MODEL = "gemini-2.5-flash"  # nomini AI Studio'da tekshiring
SYS = ("Sen matematika o'qituvchisisan. O'zbek tilida, qisqa va bosqichma-bosqich tushuntir. "
       "Agar 'To'g'ri javob' berilgan bo'lsa, yechim aynan shu javobga kelsin.")


def sympy_answer(q: str):
    try:
        return str(do_solve(q)) if "=" in q else str(simplify(P(q)))
    except Exception:
        return None


async def explain(update: Update, ctx: ContextTypes.DEFAULT_TYPE):
    q = " ".join(ctx.args)
    if not q:
        return await update.message.reply_text("Masalan: /explain 2x+3=7")
    ans = sympy_answer(q)
    prompt = f"Masala: {q}\nTo'g'ri javob: {ans}" if ans else f"Masala: {q}"
    try:
        r = await client.aio.models.generate_content(
            model=MODEL, contents=prompt,
            config=types.GenerateContentConfig(system_instruction=SYS))
        await update.message.reply_text(r.text[:4000])
    except Exception as e:
        await update.message.reply_text(f"Xato: {e}")


app = ApplicationBuilder().token(TOKEN).build()
app.add_handler(CommandHandler("start", start))
for n in OPS:
    app.add_handler(CommandHandler(n, make_handler(n)))
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, plain))
app.add_handler(CommandHandler("explain", explain))
app.run_polling()
