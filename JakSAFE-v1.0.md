# Hazard Compiler

data yg dari json kan disimpan di sql raw,
kalau ada data rt yang sama di dalam rentang 6 jam, diambil yang worst casenya..
data banjir yang udah di filter itu yang disimpan di dalam fl_event
kejadian yang dicompile diambil dari table fl_event muai dari t0(periode awal banjir) sampai t1(waktu request)
dari data ini kalu ada data di rt yang sama baru dihitung lama banjirnya..

itu ada di logic lama banjirnya..
dihitungnya per 6 jam..
6/24 = 0.25
jadi misalnya dua hari, ada 8 laporan berarti 0.25*8 = 2 hari..
trus hari ke 3 ga aada laporan..
ada laporan lagi di hari ke empat, misalnya 2 laporan, jadi 0.25+0.25 = 0.5
jadi banjir di RT itu udah selama 2.5 hari
berarti masuk ke kategori 1 -4 hari..

oh oke dijumlahin ya
nah kalo bolongnya agak lama gmn?
misalkan kita rekap 1 bulan
di awal bulan ada banjir 5 hari
lalu off 10 hari
ada lagi 5 hari
itu gmn?



sama.. logicnya seperti itu juga..
10 hari off nya itu sama sekali ga ada laporan banjir atau cuma di satu rt aja yg off?
off untuk rt itu aja

iya logicnya seperti itu..
karena masih dalam satu periode pengamatan banjir..

jadi tetap dijumlahkan untuk lama waktunya, dan value banjirnya diambil yang tertinggi ya?

iya, tapi untuk banjirnya diambil rata-ratanya..

Oh bukan diambil max nya?
pembedanya apa kez? yg diambil max dan yang dirataratakan?



okey
Oh sori
 baru ngeh
yg diambil worstcase itu adalah  kalau kita compile dalam 6 jam nya ya?
logic yg itu tetap kan?
cuma kalau dalam multiple 6 jam-an, baru kita rata2kan?
CMIIW