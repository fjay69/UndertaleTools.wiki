Hello! My name is Freddy Jason, and I want to tell you how to add a new font to Undertale.

We will need:

-Download this, it has the things for dumping and repacking. (UPDATED WITH NEEDED FILES)

    The game itself. This method is suitable for any game made in Game Maker.

    Game Maker: Studio. You can get it for free via, Steam.

    Graphics editor with support for alpha channel (transparency).

    Straight arms.

IMPORTANT NOTE: If you use Translatale to translate the game, remember that the gmktool inside it wiil not be able to dump or repack files from the data.win after adding in the new fonts. So, translate what you want to test, including the special characters, before adding the new font. Also, if you use Translatale, you can skip step 10 and just let the “trasnlate.txt” file blank.

Unpack the data.win file from Undertale using my utility WinExtract. To start it conveniently create a bat file. With this structure:

`winextract [path to the data.win file] [path of where to extract the files] [-tt]`
`pause`

For example:

`winextract D:\Games\Undertale\data.win D:\Undertale_data\`
`pause`

(Use -tt argument, if you want to create STRG.txt copy for using with TranslaTale.)

Let’s take a look at what the utility has unpacked.

    CHUNK Folder – contains whole chunks which are only necessary when packaging the game back.
    AUDO Folder – contains every sound of the game.
    FONT Folder – It contains the extracted fonts and sprites for fonts.
    FONT_new folder – It will be used to replace the fonts with new ones.
    TXTR folder – It contains sprite sheets of the game.
    original.strg file – It contains all the strings constants used in the games.
    translate.strg file – It will contain the translated strings.

Create a project in Game Maker: Studio. I usually load the default demo project.

Create a new font. You must have the same font that you use in the game. Create it and choose the Font Family you want in the new font properties. Turn anti-aliasing and high quality off for pixel look.

Click in the “+” symbol to change the font range and add the necessary symbols.

Save the project.

Go to the directory of the dumped Undertale files, Ex: %project folder%/fonts. Here, including the standard fonts of the game, will lie the fonts that we will add into Undertale.

Copy new fonts and sprites into FONT_new folder.

Now edit patch.txt. Each line contains 2 parameters, separated by semicolons. For example:

`2;2_new.gmx`

The order of the parameters: the index of the replaced font, name of new font *.gmx file.

Use special tool for editing translate.strg.

![strings editor](http://i83.fastpic.ru/big/2016/1218/a9/0e8a4d0bab86fa974f79ef214484d4a9.png)

Everything is ready to be repacked with WinPack:

`winpack D:\Undertale_data\ D:\Games\Undertale\data.win -tt`
`pause`

Use -tt argument, if you using TranslaTale.
Use -correctTXTR for new data.win format.

Done!

It's very chaotic instruction. If you don't understand, please contact Skype fjay69. Please note that my time zone is - GMT + 3.

(So, yeah, this was translated by MEX, a Brazilian, translating from Russian to English :v I personally think it is indeed, very well explained.)
