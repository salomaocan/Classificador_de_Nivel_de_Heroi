# Classificador_de_Nivel_de_Heroi

Este é um exercício do Bootcamp blip-logica-de-programacao da DIO.
// O objectivo é criar um olgaritmo que verifikue o nivel de um heroi "DIO" e apresente o resutado na tela com o nome do heroi e o vivel em que ele está.
Tem sido uma experiência de aprendizagem boa, está de parabens a DIO.


let nome = "DIO";
let xp = 8000; 


let nivel;

if (xp < 1001) {
    nivel = "Ferro";
} else if (xp >= 1001 && xp <= 2000) {
    nivel = "Bronze";
} else if (xp >= 2001 && xp <= 5000) {
    nivel = "Prata";
} else if (xp >= 5001 && xp <= 7000) {
    nivel = "Ouro";
} else if (xp >= 7001 && xp <= 8000) {
    nivel = "Platina";
} else if (xp >= 8001 && xp <= 9000) {
    nivel = "Ascendente";
} else if (xp >= 9001 && xp <= 10000) {
    nivel = "Imortal";
} else { // xp >= 10001
    nivel = "Radiante";
}


console.log(`O Herói de nome ${nome} está no nível de ${nivel}`);
