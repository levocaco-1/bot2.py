import discord
import random
import os 
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix='$', intents=intents)
@bot.event
async def on_ready():
    print(f'{bot.user} olarak giriş yaptık')

@bot.command()
async def mem(ctx):
    temp=random.choice(os.listdir('images'))
    with open(f'images/{temp}', 'rb') as f:
        # Dönüştürülen Discord kütüphane dosyasını bu değişkende saklayalım!
        picture = discord.File(f)
   # Daha sonra bu dosyayı bir parametre olarak gönderebiliriz!
    await ctx.send(file=picture)
 
bot.run("MTQzNDU5ODMzNDM0MTA1NDY2NA.GuP4Zn.5nyKKqWC6zjKTSK2-BKip6Nl3rzQ2XiK35AO-4")
