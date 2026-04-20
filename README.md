import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { useState } from "react";

const categories = [ { id: "medsos", name: "💗 Medsos Needs" }, { id: "apps", name: "📱 Aplikasi Premium" }, { id: "games", name: "🎮 Game Needs" }, { id: "school", name: "📚 School Needs" }, ];

const catalog = { medsos: [ // TIKTOK FYP { name: "TikTok FYP 1.000 view + 100 like", price: "3.100 IDR" }, { name: "TikTok FYP 2.000 view + 150 like", price: "5.700 IDR" }, { name: "TikTok FYP 3.000 view + 200 like", price: "7.500 IDR" }, { name: "TikTok FYP 4.000 view + 250 like", price: "9.000 IDR" }, { name: "TikTok FYP 5.000 view + 300 like", price: "10.800 IDR" }, { name: "TikTok FYP 10.000 view + 500 like", price: "12.900 IDR" },

// LIKE
{ name: "TikTok Like 100", price: "2.000 IDR" },
{ name: "TikTok Like 200", price: "4.000 IDR" },
{ name: "TikTok Like 300", price: "6.000 IDR" },
{ name: "TikTok Like 400", price: "8.000 IDR" },
{ name: "TikTok Like 500", price: "10.000 IDR" },
{ name: "TikTok Like 600", price: "12.000 IDR" },
{ name: "TikTok Like 700", price: "14.000 IDR" },
{ name: "TikTok Like 800", price: "16.000 IDR" },
{ name: "TikTok Like 900", price: "18.000 IDR" },
{ name: "TikTok Like 1000", price: "20.000 IDR" },

// VIEW
{ name: "TikTok View 100", price: "100 IDR" },
{ name: "TikTok View 200", price: "200 IDR" },
{ name: "TikTok View 300", price: "300 IDR" },
{ name: "TikTok View 400", price: "400 IDR" },
{ name: "TikTok View 500", price: "500 IDR" },
{ name: "TikTok View 900", price: "900 IDR" },
{ name: "TikTok View 1000", price: "1.000 IDR" },

// SAVE
{ name: "TikTok Save 100", price: "800 IDR" },
{ name: "TikTok Save 200", price: "1.600 IDR" },
{ name: "TikTok Save 300", price: "2.400 IDR" },
{ name: "TikTok Save 400", price: "3.200 IDR" },
{ name: "TikTok Save 500", price: "4.000 IDR" },
{ name: "TikTok Save 900", price: "7.200 IDR" },
{ name: "TikTok Save 1000", price: "8.000 IDR" },

// SHARE
{ name: "TikTok Share 100", price: "600 IDR" },
{ name: "TikTok Share 200", price: "1.200 IDR" },
{ name: "TikTok Share 300", price: "1.800 IDR" },
{ name: "TikTok Share 400", price: "2.400 IDR" },
{ name: "TikTok Share 500", price: "3.000 IDR" },
{ name: "TikTok Share 900", price: "5.400 IDR" },
{ name: "TikTok Share 1000", price: "6.000 IDR" },

// TELEGRAM
{ name: "Telegram Subs 100", price: "3.500 IDR" },
{ name: "Telegram Subs 200", price: "7.000 IDR" },
{ name: "Telegram Subs 300", price: "10.500 IDR" },
{ name: "Telegram Subs 400", price: "14.000 IDR" },
{ name: "Telegram Subs 500", price: "17.500 IDR" },

{ name: "Telegram React 100", price: "600 IDR" },
{ name: "Telegram React 200", price: "1.200 IDR" },
{ name: "Telegram React 300", price: "1.800 IDR" },
{ name: "Telegram React 400", price: "2.400 IDR" },
{ name: "Telegram React 500", price: "3.000 IDR" },

{ name: "Telegram View 1.000", price: "600 IDR" },
{ name: "Telegram View 2.000", price: "1.200 IDR" },
{ name: "Telegram View 3.000", price: "1.800 IDR" },
{ name: "Telegram View 4.000", price: "2.400 IDR" },
{ name: "Telegram View 5.000", price: "3.000 IDR" },

// INSTAGRAM
{ name: "Instagram Followers 100 (indo)", price: "7.000 IDR / bule 4.000 IDR" },
{ name: "Instagram Followers 200", price: "14.000 IDR / 8.000 IDR" },
{ name: "Instagram Followers 300", price: "21.000 IDR / 12.000 IDR" },
{ name: "Instagram Followers 400", price: "28.000 IDR / 16.000 IDR" },
{ name: "Instagram Followers 500", price: "35.000 IDR / 20.000 IDR" },

{ name: "Instagram Likes 100", price: "5.000 IDR / 2.000 IDR" },
{ name: "Instagram Likes 200", price: "10.000 IDR / 4.000 IDR" },
{ name: "Instagram Likes 300", price: "15.000 IDR / 6.000 IDR" },
{ name: "Instagram Likes 400", price: "20.000 IDR / 8.000 IDR" },
{ name: "Instagram Likes 500", price: "25.000 IDR / 10.000 IDR" },

{ name: "Instagram Views 100", price: "600 IDR" },
{ name: "Instagram Views 200", price: "1.200 IDR" },
{ name: "Instagram Views 300", price: "1.800 IDR" },
{ name: "Instagram Views 400", price: "2.400 IDR" },
{ name: "Instagram Views 500", price: "3.000 IDR" },

{ name: "Instagram Reels Views 1.000", price: "600 IDR" },
{ name: "Instagram Reels Views 2.000", price: "1.200 IDR" },
{ name: "Instagram Reels Views 3.000", price: "1.800 IDR" },
{ name: "Instagram Reels Views 4.000", price: "2.400 IDR" },
{ name: "Instagram Reels Views 5.000", price: "3.000 IDR" },

{ name: "Instagram Share 5", price: "500 IDR" },
{ name: "Instagram Share 10", price: "1.000 IDR" },
{ name: "Instagram Share 50", price: "5.000 IDR" },
{ name: "Instagram Share 100", price: "10.000 IDR" },
{ name: "Instagram Share 500", price: "50.000 IDR" },

],

apps: [
  // CAPCUT
  { name: "Capcut Sharing 7 hari", price: "2.800 IDR" },
  { name: "Capcut Sharing 14 hari", price: "4.800 IDR" },
  { name: "Capcut Private 7 hari", price: "4.600 IDR" },
  { name: "Capcut Private 14 hari", price: "7.200 IDR" },
  { name: "Capcut Private 28 hari", price: "12.300 IDR" },
  { name: "Capcut Private 35 hari", price: "14.200 IDR" },
  { name: "Capcut Private 42 hari", price: "16.500 IDR" },
  { name: "Capcut Private 3 bulan", price: "19.600 IDR" },
  { name: "Capcut Lifetime", price: "29.700 IDR" },

  // MEITU
  { name: "Meitu Private 7 hari (acc B)", price: "2.700 IDR" },
  { name: "Meitu Private 7 hari (acc S)", price: "5.700 IDR" },
  { name: "Meitu 1 bulan (alldev)", price: "19.800 IDR" },

  // DRAMABOX
  { name: "Dramabox 1 bulan", price: "7.500 IDR" },
  { name: "Dramabox 1 bulan iOS", price: "9.200 IDR" },
  { name: "Dramabox 1 tahun", price: "23.200 IDR" },

  // ALIGHT MOTION
  { name: "Alight Motion 6 bulan (acc B)", price: "4.500 IDR" },
  { name: "Alight Motion 1 tahun private (acc B)", price: "7.000 IDR" },
  { name: "Alight Motion 1 tahun private (acc gene)", price: "950 IDR" },
  { name: "Alight Motion 1 tahun private (acc S)", price: "8.000 IDR" },

  // YOUTUBE
  { name: "YouTube Famplan 1 bulan", price: "3.600 IDR" },
  { name: "YouTube Famplan 2 bulan", price: "7.200 IDR" },
  { name: "YouTube Individual 1 bulan", price: "8.200 IDR" },
  { name: "YouTube Famhead 1 bulan", price: "13.000 IDR" },

  // CANVA
  { name: "Canva Member 1 hari", price: "800 IDR" },
  { name: "Canva Member 1 bulan", price: "3.900 IDR" },
  { name: "Canva Member 1 tahun", price: "5.900 IDR" },
  { name: "Canva Lifetime", price: "8.100 IDR" },
  { name: "Canva Admin 1 bulan", price: "4.500 IDR" },
  { name: "Canva Admin Lifetime", price: "16.500 IDR" },
  { name: "Canva Owner 1 bulan", price: "5.500 IDR" },
  { name: "Canva Owner 2 bulan", price: "13.000 IDR" },

  // CHATGPT
  { name: "ChatGPT Private 1 bulan (head/nogar)", price: "14.500 IDR" },
  { name: "ChatGPT Private 1 bulan (fullgar)", price: "23.000 IDR" },
  { name: "ChatGPT Sharing 1 bulan (24 jam)", price: "10.800 IDR" },
  { name: "ChatGPT Sharing Plus/fullgar", price: "13.800 IDR" },

  // LOKLOK
  { name: "Loklok Basic 1 bulan", price: "14.300 IDR" },
  { name: "Loklok Basic 1 bulan (3 user)", price: "15.000 IDR" },
  { name: "Loklok Standar 1 bulan", price: "17.500 IDR" },
  { name: "Loklok Standar 1 bulan (3 user)", price: "18.500 IDR" },

  // VIDIO
  { name: "Vidio Sharing 1 bulan mobile", price: "15.500 IDR" },
  { name: "Vidio Sharing 1 bulan alldev", price: "19.600 IDR" },
  { name: "Vidio Private 1 tahun TV", price: "5.500 IDR" },
  { name: "Vidio Private 1 tahun TV (garansi 6 bulan)", price: "12.500 IDR" },
  { name: "Vidio Private 1 bulan mobile", price: "24.500 IDR" },

  // WINK
  { name: "Wink Android 7 hari (acc B)", price: "4.700 IDR" },
  { name: "Wink Android 7 hari (acc S)", price: "5.300 IDR" },
  { name: "Wink Android 1 bulan (acc B)", price: "16.800 IDR" },
  { name: "Wink Android 1 bulan (acc S)", price: "18.800 IDR" },
  { name: "Wink iOS 7 hari", price: "7.800 IDR" },
  { name: "Wink iOS 1 bulan", price: "21.000 IDR" },

  // DISNEY
  { name: "Disney 1 hari (10 user)", price: "4.000 IDR" },
  { name: "Disney 1 bulan (10 user)", price: "14.500 IDR" },
  { name: "Disney Private basic 1 bulan", price: "74.000 IDR" },
  { name: "Disney Private premium 1 bulan", price: "95.500 IDR" },

  // SPOTIFY
  { name: "Spotify Famplan 1 bulan", price: "19.500 IDR" },
  { name: "Spotify Individual 1 bulan", price: "25.500 IDR" },
  { name: "Spotify Alldev 3 bulan", price: "40.500 IDR" },

  // NETFLIX
  { name: "Netflix 1P1U 1 bulan", price: "24.500 IDR" },
  { name: "Netflix 1P2U 1 bulan", price: "17.500 IDR" },
  { name: "Netflix Semi Private 1 bulan", price: "26.500 IDR" },
  { name: "Netflix Private 1 bulan", price: "160.000 IDR" },

  // GETCONTACT
  { name: "Getcontact Cek", price: "800 IDR" },
  { name: "Getcontact Private 1 bulan", price: "14.000 IDR" },

  // DUOLINGO
  { name: "Duolingo 1 bulan invite", price: "6.000 IDR" },
  { name: "Duolingo 1 bulan via link", price: "7.500 IDR" },
  { name: "Duolingo 1 bulan head", price: "10.000 IDR" },

  // VIU
  { name: "Viu 1 bulan", price: "400 IDR" },
  { name: "Viu 1 tahun", price: "1.150 IDR" },

  // IQIYI
  { name: "Iqiyi 1 bulan premium", price: "43.000 IDR" },
  { name: "Iqiyi 1 tahun premium", price: "32.000 IDR" },
], 
games: [
  // WEEKLY DIAMOND
  { name: "WDP Fast", price: "28.000 IDR" },
  { name: "WDP Semifast", price: "26.000 IDR" },
  { name: "WDP Slow", price: "25.000 IDR" },
  { name: "WDP Sore", price: "26.000 IDR" },
  { name: "WDP 1x ID", price: "22.000 IDR" },
  { name: "WDP Global", price: "24.000 IDR" },
  { name: "WDP Brazil", price: "23.000 IDR" },
  { name: "WDP x2", price: "59.500 IDR" },
  { name: "WDP x3", price: "89.200 IDR" },

  // MLBB DIAMOND
  { name: "MLBB 3 DM", price: "1.500 IDR" },
  { name: "MLBB 5 DM", price: "2.500 IDR" },
  { name: "MLBB 15 DM", price: "5.300 IDR" },
  { name: "MLBB 28 DM", price: "8.500 IDR" },
  { name: "MLBB 56 DM", price: "17.300 IDR" },
  { name: "MLBB 88 DM", price: "24.700 IDR" },
  { name: "MLBB 113 DM", price: "31.600 IDR" },
  { name: "MLBB 148 DM", price: "40.800 IDR" },
  { name: "MLBB 296 DM", price: "78.500 IDR" },

  // FREE FIRE DIAMOND
  { name: "FF 5 DM", price: "1.500 IDR" },
  { name: "FF 20 DM", price: "4.300 IDR" },
  { name: "FF 50 DM", price: "8.000 IDR" },
  { name: "FF 70 DM", price: "10.400 IDR" },
  { name: "FF 100 DM", price: "15.300 IDR" },
  { name: "FF 140 DM", price: "20.200 IDR" },
  { name: "FF 210 DM", price: "29.500 IDR" },
  { name: "FF 280 DM", price: "39.200 IDR" },
  { name: "FF 360 DM", price: "49.000 IDR" },

  // ROBUX GAMEPASS
  { name: "Robux 100", price: "12.800 IDR" },
  { name: "Robux 200", price: "25.600 IDR" },
  { name: "Robux 300", price: "38.400 IDR" },
  { name: "Robux 400", price: "51.200 IDR" },
  { name: "Robux 500", price: "64.000 IDR" },
  { name: "Robux 600", price: "76.800 IDR" },
  { name: "Robux 700", price: "89.600 IDR" },
  { name: "Robux 800", price: "102.400 IDR" },
  { name: "Robux 900", price: "115.200 IDR" },
  { name: "Robux 1000", price: "128.000 IDR" },

  // ROBUX VILOG
  { name: "Robux 80", price: "16.000 IDR" },
  { name: "Robux 160", price: "30.000 IDR" },
  { name: "Robux 240", price: "45.000 IDR" },
  { name: "Robux 320", price: "58.000 IDR" },
  { name: "Robux 400", price: "73.000 IDR" },
  { name: "Robux 500", price: "76.000 IDR" },
  { name: "Robux 1000", price: "136.000 IDR" },
  { name: "Robux 1500", price: "202.000 IDR" },
  { name: "Robux 2000", price: "272.000 IDR" },

  // ROBUX + PREMIUM
  { name: "Robux 450 + Premium", price: "68.300 IDR" },
  { name: "Robux 1000 + Premium", price: "201.000 IDR" },
  { name: "Robux 2200 + Premium", price: "268.000 IDR" },

  // JOKI ML
  { name: "Warrior", price: "1.000 IDR" },
  { name: "Elite", price: "1.500 IDR" },
  { name: "Master", price: "2.000 IDR" },
  { name: "Grandmaster", price: "3.000 IDR" },
  { name: "Epic", price: "4.000 IDR" },
  { name: "Legend", price: "6.000 IDR" },
  { name: "Mythic", price: "9.000 IDR" },
  { name: "Mythic Honor", price: "12.000 IDR" },
  { name: "Mythical Glory", price: "14.000 IDR" },
  { name: "Mythical Immortal", price: "19.000 IDR" },

  // PAKET JOKI
  { name: "Warrior → Elite", price: "7.000 IDR" },
  { name: "Elite → Master", price: "18.000 IDR" },
  { name: "Master → Grandmaster", price: "22.000 IDR" },
  { name: "Grandmaster → Epic", price: "49.000 IDR" },
  { name: "Epic → Legend", price: "82.000 IDR" },
  { name: "Legend → Mythic", price: "114.000 IDR" },
  { name: "Mythic → Honor", price: "182.000 IDR" },
  { name: "Mythic Honor → Glory", price: "242.000 IDR" },

  // MODE GAME
  { name: "Classic / Win", price: "5.000 IDR" },
  { name: "Brawl / Match", price: "2.000 IDR" },
  { name: "MCL / Rising", price: "57.000 IDR" },

  // HEARTOPIA
  { name: "Heart Diamond 20", price: "10.000 IDR" },
  { name: "Heart Diamond 60", price: "19.500 IDR" },
  { name: "Heart Diamond 300", price: "78.500 IDR" },
  { name: "Heart Diamond 680", price: "174.500 IDR" },
  { name: "Heart Diamond 1280", price: "316.000 IDR" },
  { name: "Heart Diamond 1980", price: "480.500 IDR" },
  { name: "Heart Diamond 3280", price: "760.500 IDR" },
  { name: "Heart Diamond 6480", price: "1.511.000 IDR" },

  // MEMBERSHIP HEARTOPIA
  { name: "GAMG Junior", price: "12.500 IDR" },
  { name: "GAMG Full", price: "48.500 IDR" },

  // JOKI RANK ML
  { name: "Bronze → Silver", price: "8.000 - 14.000 IDR" },
  { name: "Silver → Gold", price: "14.000 - 30.000 IDR" },
  { name: "Gold → Platinum", price: "30.000 - 42.000 IDR" },
  { name: "Platinum → Diamond", price: "42.000 - 52.000 IDR" },
  { name: "Diamond → Heroic", price: "52.000 - 77.000 IDR" },
  { name: "Heroic → Grandmaster", price: "77.000 - 127.000 IDR" },

  // JOKI CS RANK
  { name: "Bronze CS", price: "3.000 IDR" },
  { name: "Silver CS", price: "4.000 IDR" },
  { name: "Gold CS", price: "5.000 IDR" },
  { name: "Platinum CS", price: "7.000 IDR" },
  { name: "Diamond CS", price: "8.000 IDR" },
  { name: "Heroic CS", price: "10.000 IDR" },
  { name: "Grandmaster CS", price: "12.000 IDR" },

  // UC PUBG GLOBAL
  { name: "UC 60", price: "17.000 IDR" },
  { name: "UC 325", price: "77.000 IDR" },
  { name: "UC 660", price: "148.000 IDR" },
  { name: "UC 1800", price: "363.000 IDR" },
  { name: "UC 3850", price: "723.000 IDR" },
  { name: "UC 8100", price: "1.433.000 IDR" },

  // UC PUBG INDONESIA
  { name: "UC 60 (ID)", price: "18.000 IDR" },
  { name: "UC 120", price: "33.000 IDR" },
  { name: "UC 180", price: "51.000 IDR" },
  { name: "UC 240", price: "63.000 IDR" },
  { name: "UC 325 (ID)", price: "78.000 IDR" },
  { name: "UC 660 (ID)", price: "149.500 IDR" },
  { name: "UC 720", price: "162.500 IDR" },
  { name: "UC 780", price: "178.000 IDR" },
  { name: "UC 840", price: "153.000 IDR" },
  { name: "UC 1800 (ID)", price: "383.000 IDR" },
  { name: "UC 3850 (ID)", price: "755.000 IDR" },
  { name: "UC 8100 (ID)", price: "1.508.000 IDR" },
  { name: "UC 16200", price: "3.012.000 IDR" },
  { name: "UC 24300", price: "4.518.000 IDR" },
  { name: "UC 32400", price: "6.020.000 IDR" },
  { name: "UC 40500", price: "7.525.000 IDR" },
],
school: [
  { name: "Jasa joki tugas sekolah", price: "Chat admin" },
  { name: "Jasa ketik", price: "Chat admin" },
  { name: "Jasa buat makalah", price: "Chat admin" },
  { name: "Jasa buat PPT", price: "Chat admin" },
  { name: "Edit video tugas", price: "Chat admin" },
  { name: "Rangkuman materi", price: "Chat admin" },
  { name: "Edit poster", price: "Chat admin" },
  { name: "Proofreading", price: "Chat admin" },

  { name: "Jasa buzzer", price: "Chat admin" },

  { name: "Akun FB + BM", price: "Chat admin" },
  { name: "Akun FB teman (ratusan/ribuan)", price: "Chat admin" },
  { name: "Akun FB spammer", price: "Chat admin" },
  { name: "Akun FB A2F ON", price: "Chat admin" },
  { name: "Akun TikTok", price: "Chat admin" },
  { name: "Akun Instagram", price: "Chat admin" },
  { name: "Akun FB Business Manager", price: "Chat admin" }
]
};

export default function MuezaaStore() { const [page, setPage] = useState("home"); const [selected, setSelected] = useState(null);

return ( <div className="min-h-screen bg-pink-50 p-4"> <h1 className="text-3xl font-bold text-center text-pink-500 mb-4"> 💗 Muezaa Store 💗 </h1>

{page === "home" && (
    <div className="text-center space-y-4">
      <p className="text-gray-600">
        Welcome to Muezaa Store ✨
        <br />
        Top up, premium apps, medsos boost & school needs 💕
      </p>

      <Button onClick={() => setPage("catalog")}>
        🌸 Lihat Catalog
      </Button>

      <div className="mt-6 text-sm">
        <p className="font-semibold">Contact Person 📞</p>
        <p>WA: https://wa.me/6285804017873</p>
        <p>Telegram: @Nana_cill</p>
        <p>TikTok: nanassini_</p>
        <p>Instagram: @aplikasimuezaa</p>
      </div>
    </div>
  )}

  {page === "catalog" && (
    <div>
      <Button className="mb-4" onClick={() => setPage("home")}>⬅ Back</Button>

      <div className="grid grid-cols-2 gap-4">
        {categories.map((cat) => (
          <Card
            key={cat.id}
            onClick={() => {
              setSelected(cat.id);
              setPage("detail");
            }}
            className="cursor-pointer hover:scale-105 transition"
          >
            <CardContent className="p-4 text-center">
              <p>{cat.name}</p>
            </CardContent>
          </Card>
        ))}
      </div>
    </div>
  )}

  {page === "detail" && (
    <div>
      <Button className="mb-4" onClick={() => setPage("catalog")}>⬅ Back</Button>

      <div className="grid gap-3">
        {(catalog[selected] || []).map((item, index) => (
          <Card key={index}>
            <CardContent className="p-4">
              <p className="font-medium">
                {typeof item === "string" ? item : item.name}
              </p>
              <p className="text-sm text-gray-500">
                {typeof item === "string" ? "Chat admin untuk harga & order 💌" : item.price}
              </p>
            </CardContent>
          </Card>
        ))}
      </div>

      <div className="mt-6 text-center text-sm text-gray-600">
        Untuk order silahkan hubungi contact person ✨
        <br />
        Banyak promo tersedia 💖
      </div>
    </div>
  )}
</div>

); }
