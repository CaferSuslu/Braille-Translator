# Braille-Translator
BrailleTranslator builds a binary tree from L/R encodings. addCharacter creates the path and stores the letter at the leaf. getSymbolNode decodes an encoding by traversing the tree. findBrailleEncoding searches the tree for a letter’s path. translateBraille reads 6-char chunks and decodes. deleteSymbol removes a letter and prunes empty nodes.
