@.cursor/rules/fastcoding-test.mdc 
# REANTY - FRONTEND TEST | FASTCODING VN

## [QUY TẮC QUY ĐỔI FIGMA → CSS] (áp dụng cho toàn bộ project)

Mọi số liệu từ Figma đều ở canvas 1920px. Khi convert sang CSS:

1. WIDTH
   - width: 1920 → width: 100% (full viewport)
   - width: 1170, left: 375 → max-width: 1170px; margin: 0 auto (centered container)
   - width: 1470, left: 210 → max-width: 1470px; margin: 0 auto (wide container)
   - width nhỏ cố định (icon, button, card...) → giữ nguyên px

2. HEIGHT
   - height của section lớn → min-height: Xpx (để content tự giãn)
   - height nhỏ cố định (topbar 48px, navbar 55px...) → giữ nguyên px

3. TOP / LEFT (khoảng cách giữa các section)
   - KHÔNG dùng top/left tuyệt đối cho layout chính
   - Tính gap giữa 2 section: gap = top(B) - (top(A) + height(A))
   - Gap đó → padding-top hoặc padding-bottom của section
   - Ví dụ: top(B)=1820, top(A)=1118, height(A)=582 → gap=120px → padding: 120px 0

4. LEFT trong group "nằm giữa"
   - Nếu left ≈ (1920 - width) / 2 → đó là centered → margin: 0 auto
   - KHÔNG dùng left: Xpx

5. POSITION ABSOLUTE
   - Chỉ dùng cho các element thật sự float: card, badge, icon trang trí, arrow SVG
   - Tính % hoặc px tương đối với parent gần nhất

6. BORDER / BORDER-RADIUS
   - Copy y chang từ Figma (đây là giá trị thật)

---

đầu tiên là chia group lớn cho t 
theo thiết kế thì 
"header hero"width: 1920.5;
height: 997.6636962890625;
left: 0.48px;
angle: 0 deg;
opacity: 1;

bên dưới là group " commercial real estate " nằm giữa
với width: 1170;
height: 582.3309326171875;
top: 1118.1px;
left: 375.48px;
angle: 0 deg;
opacity: 1;
border-width: 1px;
border: hex 1px solid #F5F5F5 

bên dưới là group "Dream living space" nằm giữa
width: 1194.7578125;
height: 669.68896484375;
top: 1820.44px;
left: 374.76px;
angle: 0 deg;
opacity: 1;

bên dưới là group "About home" năm giữa 
width: 1209.668212890625;
height: 573.5758666992188;
top: 2610.12px;
left: 374.76px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Services"
width: 1929.4813232421875;
height: 1119.2982177734375;
top: 3303.12px;
left: 2.21px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Property Housy Real Estate Website" nằm giữa 
width: 1172.671875;
height: 700;
top: 4542.24px;
left: 373.66px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Unit no. 9A" 
width: 1920;
height: 509.3193359375;
top: 5361.92px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Testimonial"  nằm giữa 
width: 1440;
height: 850;
top: 5867.23px;
left: 240px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Renting Real Estate Landing Page CTA"
width: 1440;
height: 650;
top: 6759.18px;
left: 240px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Blog Housy Real Estate Website" nằm giữa
width: 1170;
height: 824;
top: 7470.39px;
left: 376px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Blog Housy Real Estate Website" nằm giữa

width: 1170;
height: 824;
top: 7470.39px;
left: 376px;
angle: 0 deg;
opacity: 1;

bên dưới là group "Contact with us" nằm giữa 
width: 1168.486328125;
height: 801.3086547851562;
top: 8414.69px;
left: 370.76px;
angle: 0 deg;
opacity: 1;
border-radius: 8px;

cuối cùng là footer 
width: 1920;
height: 502;
top: 9348px;
angle: 0 deg;
opacity: 1;


=> ở đây cụm "nằm giữa" ám chỉ những group này không có background riêng hoặc kích thước nhỏ và được bố trí căn lề nằm giữa (trái bằng phải) còn các group còn lại là có background riêng dẫn tới kích thước có thể chiếm toàn site 




Phần 2 
chi tiết bên trong header hero 
đầu tiên tỏng header hero sẽ có 1 nhóm trên cùng tên là "top" 
chiều dài và chiều rộng là width: 1920;
height: 48;
left: 0.48px;
angle: 0 deg;
opacity: 1;
ở dưới cùng của header hero sẽ là 1 group con tên "header hero"
width: 1920;
height: 849;
top: 148.66px;
left: 0.98px;
angle: 0 deg;
opacity: 1;
khoảng trống ở giữa sẽ chứa 1 group tên "navber" nằm căn giữa 
width: 1470.0994873046875;
height: 54.6121826171875;
top: 60.73px;
left: 210.38px;
angle: 0 deg;
opacity: 1;


----- 
đầu tiên là trong header hero /top 
background sẽ là màu #071C1F
trình bày trước cho t 1 group với độ rộng - cho group này nằm giữa "top"
(width: 1428.2685546875;
height: 21;
top: 13px;
left: 240.48px;
angle: 0 deg;
opacity: 1;
)
tiếp đến trình bày trong group này 
theo lượt : 1 icon  gmail  (style của Remix Icon tont màu #FF5A3C)
tiếp đến là 1 text Info@webmail.com  (font Poppins Regular màu #FFFFFF)
** khoảng cách giữa icon và text là khá ngắn 
tiếp đến cũng tương tự như vậy làm cho t 1 icon location(cùng style) cũng màu FF5A3C và chữ "547 ns tower St. anglo City, USA" 
** khoảng cách  giữa mail và location cách 1 đoạn ngắn nhưng ko cách nhau xa lắm 
tiếp đến là phần cuối của cái group sẽ trình bày các icon của các mạng xã hội (facebook,twiter(riêng icon này của twiter là màu #FF5A3C),instagram,Pinterest ) các icon này đều theo stle remix icon , đều màu #ffffff ngoại trừ icon tiwtẻ thì khác màu  )

------
bên dưới headertop ta có navber 
ở đây t tạo trước cho t 1 group có chiều dài chiều rộng bènigma chưa quy đổi như sau 
width: 1470.0994873046875;
height: 54.6121826171875;
top: 60.73px;
left: 210.38px;
angle: 0 deg;
opacity: 1;

theo lượt , đầu tiên sẽ là logo images/logo.png lưu ý căng chỉnh kích thước sao cho khớp 
