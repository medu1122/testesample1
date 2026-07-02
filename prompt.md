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

theo lượt , đầu tiên sẽ là add logo vào group con trong header hero/navber  "images/logo.png" lưu ý căng chỉnh kích thước sao cho khớp và không bị lệch khỏi group 
tiếp đến chạy về phía bên phải 1 đoạn là Home , About, Feature, Market, Services, Contract, Log in (các nav này đều có màu #233638 ), và 1 button sign up (backgrounf button là màu FF5A3C text bên trong màu #ffffff) - khoảng cách các phần này đều nhau , riêng khoảng cách từ logo cho tới nav thì khá xa 
khi click phần nào trên nav thì phần đó sẽ chuyển sang màu #FF5A3C kèm gạch dòng ở dưới , 

bên dưới navbar sẽ là headerhero - đây là group có tên "header hero" nằm dưới header hero/navbar
bắt đầu với background chính của group này sẽ có mã màu #F2F6F7
tiếp theo tạo cho t bên trong group header hero này một group con có tên "image box"
với thuộc tính "width: 418;
height: 80;
top: 884.58px;
left: 240.48px;
angle: 0 deg;
opacity: 1;
"
nó sẽ nằm trong group header hero tại vị trí cách trái 50px, cách phải 30px , làm một border màu xanh để t có thể dễ nhìn được cái group imagebox này  

-> bên trong group imagebox sẽ có các nhóm con như sau 
group 1 tên house 1 , group 2 tên house 2, group 3 tên house 3 
3 group này trước tiên cứ quy định rõ về kích thước là hình vuông có màu #C4C4C4
và 1 text tên group tỏng đó font Poppins với màu #FFFFFF
3 group này sẽ nằm từ bên trái trong group "imagebox" và nằm xen kẻ nhau ko có khoảng trống , về kích thước , group nào được chọn sẽ có kích thước cao bằng chiều cao cảu group (imagebox) còn 2 cái còn lại sẽ nhỏ lại khoảng 20% so với cái được chọn (bao gồm về chiều cao và chiều rộng) 
kế tiếp 3 group này tạo 1 group vector riêng ,trong này chứa 1 thanh vector đen và 2 thanhvector màu (#EBEBEB) tạm hiểu là mỗi thanh vector tương hưng với 1 group house đã chọn 
bên cạnh group vector này sẽ là 1 group nữa nhưng chỉ hiện số chạy từ 1->3 , tương ứng với house được chọn thì số sẽ được tô màu đen và phóng to lên , các số còn lại thì màu #627193 và chiều cao thấp hơn 40%



bên trong group header hero 
tạo cho t 1 group con có tên là graphics các thông số như chiều dài chiều rộng và vị trí để t tuỳ chỉnh 
bên trong group graphics này tạo cho t các group con 1 group vuông tên là revenua , 1 group tên là shows ,1 group khác tên là vector  , 3 group này đều có đầy đủ các thuộc tính tỏng css để t thuận tiện tỏng viẹc edit , ngoài ra để màu border giúp t

trong group shows tạo một group con bên trong tên là chilrend-shows
vị trí nằm dưới góc phải của show , cạnh dưới và cạnh phải dính với cạnh của shows , ngoài ra chỉ riêng góc trái trên của group này là bo tròn
bổ sung background cho gỏup childrend này màu #FF5A3C , text "How it works" màu trắng , 1 hình tròn màu trắng và 1 tam giác màu FF5A3C nhỏ nằm đè trên hình tròn đó t

TRONG group revenue tạo t 1 item tên là icon , 1 text ghi số tiền , và 1 text ghi chữ , 3 item này vị trí sẽ dc config bởi t ko phải nằm cố dịnh ngang dọc gì  
đặc biệt là group tên icon sẽ sử dụng "images/icon-revenue.png"

----------
tạo 1 group ngang bậc với group graphics , tuy nhiên vị trí layer của nó nằm dưới group graphics - trong này sẽ có 2 item text , và 1 group button 
nhớ trình bày rõ ràng css để t tự config , tiếp đến là làm border màu cho gỏup này (chỉ group thôi còn các item bên trong thì k cần )

--------
phần 3 
trong group bổ sung thêm 1 text " Commercial real estate and office" đây là text title chính , và 1 text "Work with Renting brokers who help you to get started with smart tools to." là desc=> 2 text này 1 title nằm trên và desc nằm dưới , và cả 2 đều  nằm giữa web  
tạo 1 group có tên "contant box" bên tròng gồm 3 group con , nằm ngang và hình vuống gap bằng nhau nằm cách đều nhau , đặc điểm hình vuông này là có chỉ số bo góc 

3 box này sẽ làm lần lượt từ trái sang phải nội dung bên trong từng box sẽ như sau 
box đầu tiên có 1 icon "images/iconbox1" bên dưới sẽ có text tittle "Buyer Guides" bên dưới sẽ có 1 text desc "Nurture valuable leads into customers, and turn one time." backgorund sẽ là nền trắng

tương tự box thứ 3 cũng giống box 1 sẽ sử dungj background trắng , icon "images/iconbox3", title "Seller Guides" , desc"Get professionally-written content that attracts qualified." 

riêng box 2 sẽ hơi khác , nó sử dụng background #FF5A3C , chữ trắng , phần nội dung bên trong thì bị đẩy lên trên 1 chút trông hơi lêchj và ko thẳng hàng với 2 box còn lại (chỉ về vị trí mặt nội dung bên trong còn kích thước vị trí box thì ko ảnh hưởng )
---------
phần 4
dream living space 
ở group này , chiều dài của nó bằng chiều dài của 3 box bên trên , nhằm là để đảm bảo tính cân đối và đều cho giao diện , xây dựng cho t 1 border , mọi nội dung của group sẽ nằm gói gọn tỏng border này , ko nằm ngoài 
chỉnh các chỉ số chiều dài chiều rộng và vị trí để t có thể tuỳ ý chỉnh sửa , nhớ comment bên cạnh để t hiểu chỉ số có tác dụng gì 
về mặt layer sẽ có 1 tấm chữ nhật , 1 tấm chữ nhật khác layer trên , và 1 group hình vuông nhỏ với content bên trong như này màu backgorund "#071C1F" có 1 ngôi sao màu " #FF5A3C" và text "5 Star Rating"
đó là phần bên trái , còn qua bên phải tý thì có các layer sau 
trên sẽ là tilte to "Dream living Spaces setting New Build"
dưới là desc "SeaWire Web is a wireframe kit that has more than 15 popular categories and more than 200 screens" màu :#899AA2:
bên dưới cả hai là các group được trình bày từ trên xuống 
group 1 icon "images/dreamLV-icon1.png" nằm bên trái và bên phải là title "The perfect Rsidencye" bên dưới title là desc "Take a deep dive and browse origin neighborhood photos." 
cách trình bày là icon sẽ nằm cạnh title nhưng ko cao hơn title (có nghĩa là vị trí của nó chứ không phải là kích thước của nó)
group 2 icon "images/dreamLV-icon2.png" nằm bên trái và bên phải là title "Global Arhitect Experts" bên dưới title là desc "Take a deep dive and browse origin neighborhood photos." riêng background này cần màu sáng hơn bth , (cho phép t chỉnh dài rộng cho group này)
group 3 giống group 1 (mages/dreamLV-icon2.png)(title Built-in a storage capable)(desc Take a deep dive and browse origin neighborhood photos.) 
t sẽ cung cấp hình mẫu về giao diện để m xem qua và hiểu cấu trúc 
-------
phần 5
group about home
t cần m cho phép t chỉnh sửa về size của  border bao gọn của group này các item sẽ nằm gọn bên trong 
nội dung bên tỏng group này sẽ có như sau 
đầu tiên góc trái sẽ hiển thị logo (images/abouthome-logo.png)
bên dưới là title lớn của group này "Today sells properties"
bên dưới là desc "SeaWire Web is a wireframe kit that has more than 15 popular categories and more than 200 screens"
bên dưới làm 1 group lớn chứa các item sau được trình bày theo kiểu list , text sẽ có màu #899AA2 , đầu mỗi dòng sẽ có 1 ô vuông màu #FF5A3C nhỏ ví như là 1 gạch đầu dòng nhưng mà ở dạng hình vuông vậy 
các text bao gồm "Live Music concert at Newyork"  "Our best boat Tour is j us t for you" "Live Music concert at Newyork" "Our best boat Tour is j us t for you" "Live Music concert at Newyork" 
bên dưới group này sẽ là 1 bản copy group "header hero image box" cứ copy lại nguyên cấu trúc giống vậy bỏ vào không cần m phải chế hay sửa đổi bổ sung gì thêm 
đấy là bên trái tiếp theo là bên phải sẽ có 
3 tấm hình chữ nhật màu #C4C4C4 , 1 tấm to bên trái , 2 tấm còn lại nằm bên phải , vị trí và kích thước của chúng khi đứng gần nhau sẽ tạo thành 1 hình vuôn lớn . 
t sẽ cung cấp ảnh overview về giao diện này cho m hiểu 

-----
phần 6 service group
đầu tiên trong group lớn service này chuẩn bị 1 background màu "#F2F6F7"
tiếp đến là vị trí trung tâm bên trên title "Services provide for you"
bên dưới là desc "There are many variations of passages of Lorem Ipsum available, but the majority have suffered alteration."
tiếp đến là 1 group to tên là group box cho phép chỉnh chiều dài chiều rộng và vị trí . bên trong group này sẽ là 6 group con được xếp 3 trên 3 dưới , có bo góc , background trắng (bổ sung các thuộc tính cho phép t chỉnh kích thước) . nội dung bên trong từng group như sau 
1 . 1 ô vuông bo góc , chứa icon ("images/service-icon1.png")(trong images có 6 icon tương ứng với mỗi group tự tra cứu cho t ), bổ sung them 1 chút efect shadow nhẹ cho ô vuông này  nhằm giúp nó nổi bật trên nền trắng (vì ô vuông này cũng màu trắng ))
2.bên dưới sẽ là title"Bed Rooms"
3.dưới là desc"Desktop publishing software like aldus page maker including"
4.bên dưới sẽ là link kiểu như 1 button chữ "Learn more ->"
nội dung 6 group t sẽ gửi cho m 1 tấm hình để m thấy  
-------
phần 7 Feature property group
bên trong này sẽ có các thành phần như sau 
1 trên góc trái sẽ có title chính của group " Featured Property"
bên dưới là desc #899AA2 "Find your suitable house here and stay safe and relaxe with pleasure"
cùng hàng với desc ở bên phải có 1 nhóm chũ sau (đây là group khác vì vậy thuọc tính vềvij trí kích thươc ucngx hư size các thnahf phàn bên trong có thể không giống với desc) group này có : Appartment       Vila        Land  (size chữ khá to màu #899AA2 với chữ được chọn sẽ có 1 gạch màu #FF5A3C bên dưới chỉ vậy thôi )
bên dưới cả 2 cái ở trên sẽ có 1 group tên showsfeature group này cho phép chỉnh dài dộng và chỉnh vị trí cho nó , ngoài ra sự thay đổi của nó có tác động tới các item bên trong 
bên trong group này có 3 group vuông bên trong cấu trúc các group như sau 
background cả 3 đều là "#C4C4C4" ko bo góc , dưới góc trái của mỗi group sẽ có 1 group con nữa , hình chữ nhật (background trắng),thứ tự các item trong này được bày xếp trái sang phải  . item đầu tiên là title "The Stokes Appartment" , bên dưới title là desc "#899AA2""Cleveland, United States" ngoài ra còn có 1 icon gps đơn giản remix icon màu #899AA2 đầu dòng desc 
bên dưới desc là "$2,32,120" màu "#FF5A3c" size chữ cũng cao to hơn 1 chút 
dưới góc phải sẽ có 1 khối chữ nhật màu "#FF5A3C" và trong đó có 1 mũi tên trắng "->" bên trong (lưu ý với group box 1 này thì button này sẽ có màu này còn 2 box còn lại thì button này sẽ có màu #C4C4C4 và mũi tên màu đen)
cuối cùng bên dưới cũng của tất cả (là group property lớn) sẽ có 1 button lớn hình chữ nhật viền #FF5A3C background ko màu bên trong có chữ Explore Property (màu chữ cùng màu với viền) vị trí thì nằm giữa (căn trái phải )
thông tin về text cũng như chi tiết về bố cục t sẽ gửi ảnh 
--------
phần 8 group UNIT NO.9A

trong unit-9a__inner cho một background màu #C4C4C4
từ bên trái cách khoảng 400px tạo 1 group hình chữ nhật dài 200px cao 60px 
bên trong group này đàu tiên sẽ có background màu trnagws , bo góc , bên phải sẽ có tấm hình "image/imageno9.jpg" đặt trong 1 ô vuông có bo góc , bên trong ô vuông này sẽ có 1 icon "<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
<circle cx="10" cy="10" r="10" fill="#FF5A3C"/>
<g clip-path="url(#clip0_2_362)">
<path d="M10.0002 5.33331C7.42293 5.33331 5.3335 7.42275 5.3335 9.99998C5.3335 12.5772 7.42293 14.6666 10.0002 14.6666C12.5774 14.6666 14.6668 12.5772 14.6668 9.99998C14.6668 7.42275 12.5774 5.33331 10.0002 5.33331ZM11.3406 11.8398C11.1371 12.0875 10.872 12.2546 10.5629 12.3391C10.4284 12.3756 10.367 12.4466 10.3746 12.5868C10.3804 12.7251 10.3746 12.8614 10.3727 12.9997C10.3727 13.1226 10.3094 13.1879 10.1884 13.1917C10.1096 13.1937 10.0309 13.1956 9.95215 13.1956C9.88302 13.1956 9.81388 13.1956 9.74474 13.1937C9.61415 13.1917 9.5527 13.1169 9.5527 12.9901C9.55078 12.8902 9.55078 12.7885 9.55078 12.6886C9.54886 12.4658 9.54118 12.4581 9.32801 12.4236C9.05531 12.3794 8.78645 12.3179 8.53679 12.197C8.3409 12.1009 8.31978 12.0529 8.37547 11.8455C8.41772 11.6919 8.45997 11.5383 8.50798 11.3865C8.54255 11.2752 8.5752 11.2252 8.63473 11.2252C8.6693 11.2252 8.71347 11.2425 8.773 11.2732C9.04955 11.4173 9.34337 11.4979 9.65256 11.5363C9.70441 11.5421 9.75627 11.5459 9.80812 11.5459C9.95215 11.5459 10.0923 11.519 10.2287 11.4595C10.5725 11.3097 10.6262 10.9122 10.3362 10.6741C10.2383 10.5934 10.125 10.5339 10.0078 10.482C9.70634 10.3495 9.3933 10.2496 9.10908 10.0787C8.64817 9.80217 8.35627 9.42385 8.39083 8.86308C8.42924 8.22934 8.78837 7.83372 9.37026 7.62248C9.61031 7.53606 9.61223 7.53798 9.61223 7.28832C9.61223 7.20382 9.61031 7.11932 9.61415 7.0329C9.61992 6.8447 9.65064 6.81205 9.83885 6.80629C9.85997 6.80629 9.88302 6.80629 9.90414 6.80629C9.94063 6.80629 9.97712 6.80629 10.0136 6.80629C10.029 6.80629 10.0443 6.80629 10.0578 6.80629C10.415 6.80629 10.415 6.82165 10.4169 7.20766C10.4188 7.49189 10.4188 7.49189 10.7011 7.53606C10.9181 7.57062 11.1236 7.634 11.3233 7.72234C11.4328 7.77035 11.4751 7.84717 11.4405 7.96431C11.3906 8.13715 11.3425 8.31191 11.2888 8.48283C11.2542 8.58654 11.2216 8.63455 11.1601 8.63455C11.1255 8.63455 11.0833 8.6211 11.0295 8.59422C10.753 8.45979 10.463 8.39449 10.1596 8.39449C10.1212 8.39449 10.0808 8.39641 10.0424 8.39833C9.95215 8.40409 9.86381 8.41562 9.77931 8.45211C9.47972 8.5827 9.43171 8.91301 9.68713 9.11658C9.8158 9.22028 9.96367 9.29326 10.1154 9.35663C10.3804 9.4661 10.6454 9.57172 10.897 9.70999C11.6882 10.1517 11.9033 11.1561 11.3406 11.8398Z" fill="white"/>
</g>
<defs>
<clipPath id="clip0_2_362">
<rect width="9.33333" height="9.33333" fill="white" transform="translate(5.3335 5.33331)"/>
</clipPath>
</defs>
</svg>
" nằm dưới góc trái (ko nằm sát góc)
bên cạnh hình vuônh chứa image sẽ có 1 text price $4,000 màu đen lớn , bên dưới là des "242 Metric way" #6D7781 bên dưới sẽ chứa 3 icon đàu tiên là
<svg width="30" height="30" viewBox="0 0 30 30" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect width="30" height="30" rx="15" fill="#FF5A3C" fill-opacity="0.2"/>
<path d="M8.66669 13.333H10.3333C10.2307 13.333 10.134 13.2857 10.0707 13.205C10.0073 13.1244 9.98534 13.019 10.01 12.919L10.2174 12.0904C10.3287 11.6444 10.728 11.333 11.1874 11.333H13.3334C13.8847 11.333 14.3334 11.7817 14.3334 12.333V12.9997C14.3334 13.1837 14.184 13.333 14 13.333H16C15.816 13.333 15.6667 13.1837 15.6667 12.9997V12.333C15.6667 11.7817 16.1153 11.333 16.6667 11.333H18.8127C19.272 11.333 19.6713 11.6444 19.7827 12.0904L19.99 12.919C20.0154 13.0184 19.9927 13.1244 19.9294 13.205C19.866 13.2857 19.7694 13.333 19.6667 13.333H21.3334C21.5174 13.333 21.6667 13.1837 21.6667 12.9997V10.9997C21.6667 10.081 20.9187 9.33301 20.0001 9.33301H10C9.08137 9.33301 8.33337 10.081 8.33337 10.9997V12.9997C8.33337 13.1837 8.48269 13.333 8.66669 13.333Z" fill="#FF5A3C"/>
<path d="M21.3333 13.9998H8.66666C7.748 13.9998 7 14.7478 7 15.6664V20.3331C7 20.5171 7.14934 20.6664 7.33334 20.6664C7.51734 20.6664 7.66669 20.5171 7.66669 20.3331V19.3331H22.3333V20.3331C22.3333 20.5171 22.4827 20.6664 22.6667 20.6664C22.8507 20.6664 23 20.5171 23 20.3331V15.6664C23 14.7478 22.252 13.9998 21.3333 13.9998ZM22.3333 18.6664H7.66666V17.9998H22.3333L22.3333 18.6664Z" fill="#FF5A3C"/>
</svg>
với số bên cạnh #627193 là số :2
tiép theo là icon " <svg width="30" height="30" viewBox="0 0 30 30" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect width="30" height="30" rx="15" fill="#FF5A3C" fill-opacity="0.2"/>
<path d="M11.0092 12.8739C11.1717 12.6898 11.1654 12.409 10.9894 12.2329C10.8064 12.0499 10.5095 12.0499 10.3265 12.2329L10.0964 12.463V10.5791C10.0964 10.1225 10.4679 9.75096 10.9245 9.75096C11.3812 9.75096 11.7526 10.1225 11.7526 10.5791C11.7526 10.8379 11.9625 11.0478 12.2214 11.0478C12.4803 11.0478 12.6901 10.8379 12.6901 10.5791C12.6901 9.60552 11.8981 8.81348 10.9245 8.81348C9.95099 8.81348 9.15895 9.60552 9.15895 10.5791V12.463L8.92889 12.2329C8.74586 12.0499 8.44906 12.0499 8.266 12.2329C8.08997 12.409 8.08372 12.6898 8.24618 12.8739H11.0092Z" fill="#FF5A3C"/>
<path d="M22.5313 13.8115H7.46874C7.20987 13.8115 7 14.0214 7 14.2803C7 14.5391 7.20987 14.749 7.46874 14.749H7.64508C7.88789 15.6682 8.13113 16.5872 8.37491 17.5062C8.67069 18.621 9.44376 19.4778 10.4469 19.8881L10.0136 20.4223C9.85048 20.6234 9.88129 20.9186 10.0823 21.0816C10.1692 21.1521 10.2736 21.1864 10.3773 21.1864C10.5137 21.1864 10.649 21.1271 10.7416 21.0129L11.4525 20.1365C11.5728 20.1484 11.6947 20.1551 11.8182 20.1551H18.183C18.3077 20.1551 18.4307 20.1482 18.5522 20.1362L19.2634 21.0129C19.356 21.1271 19.4913 21.1864 19.6277 21.1864C19.7314 21.1864 19.8359 21.1521 19.9227 21.0817C20.1237 20.9186 20.1545 20.6234 19.9914 20.4223L19.5572 19.887C20.5593 19.4762 21.3313 18.6195 21.6266 17.5051C21.89 16.5111 22.1306 15.6056 22.3592 14.749H22.5312C22.7901 14.749 22.9999 14.5392 22.9999 14.2803C22.9999 14.0214 22.7901 13.8115 22.5313 13.8115Z" fill="#FF5A3C"/>
</svg>
" với số bên cạnh là số :2 
tiép là "<svg width="30" height="30" viewBox="0 0 30 30" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect width="30" height="30" rx="15" fill="#FF5A3C" fill-opacity="0.2"/>
<path d="M7.8023 7.13804L10.9926 10.3283L9.67424 11.6467C9.49083 11.8301 9.49083 12.1274 9.67424 12.3109C9.85763 12.4942 10.155 12.4943 10.3384 12.3109L11.6568 10.9925L12.9965 12.3321L11.6781 13.6505C11.4947 13.8339 11.4947 14.1313 11.6781 14.3147C11.8615 14.4981 12.1589 14.4981 12.3423 14.3147L13.6607 12.9963L15.0004 14.336L13.682 15.6543C13.4986 15.8377 13.4986 16.1351 13.682 16.3185C13.8654 16.5019 14.1628 16.5019 14.3462 16.3185L15.6646 15.0001L17.0042 16.3398L15.6859 17.6581C15.5025 17.8415 15.5025 18.1389 15.6859 18.3223C15.8693 18.5057 16.1667 18.5057 16.3501 18.3223L17.6685 17.0039L19.0081 18.3436L17.6898 19.662C17.5064 19.8454 17.5064 20.1427 17.6898 20.3261C17.8732 20.5095 18.1705 20.5096 18.354 20.3261L19.6723 19.0078L22.8625 22.1982C23.1575 22.4932 22.9482 23 22.5304 23H7.47023C7.21085 23 7.00057 22.7897 7.00057 22.5303V7.47015C7.00054 7.05294 7.50686 6.84263 7.8023 7.13804ZM10.0376 19.4933C10.0376 19.7526 10.2479 19.9629 10.5073 19.9629H14.7655C15.1825 19.9629 15.3932 19.4568 15.0975 19.1611L10.8394 14.903C10.5443 14.6079 10.0376 14.8173 10.0376 15.2351V19.4933Z" fill="#FF5A3C"/>
</svg>
" với thông tin bênh cạnh là :500sqf

ngoài ra dưới cùng bên ngoài group vuông kia còn có 1 hình tròn màu #FF5A3C với 2 text riêng màu trắng bên tỏng với UNIT NO. bên trên 9A font bự bên dưới . vị trí của hình tròn này là 1 nữa nó nằm bên dưới và  cách mép trái 400px , 1 nữa nó nằm trogn nit-9a__inner  1 nữa còn lại bị loài ra ngoài 

---------
phần 8 testimonial group
1 vị trí trung tâm bên trên có dong title cho gỏup này "What our customers are saying" 
2 bên dưới ittle là desc We make sure you have a fine distance with the sickness. We make you never lose hope.
3 bên dưới sẽ chia thành 2 phàn trái phải nhưng đầu tiên là làm button mũi tên trái phải trước ở đây phía bên trái "<svg width="60" height="60" viewBox="0 0 60 60" fill="none" xmlns="http://www.w3.org/2000/svg">
<circle cx="30" cy="30" r="29.5" stroke="#FF5A3C"/>
<g opacity="0.5">
<path opacity="0.4" d="M33.7975 31.1903L37.4967 31.5175C38.3269 31.5175 39 30.8378 39 29.9996C39 29.1613 38.3269 28.4817 37.4967 28.4817L33.7975 28.8088C33.1463 28.8088 32.6183 29.3419 32.6183 29.9996C32.6183 30.6583 33.1463 31.1903 33.7975 31.1903Z" fill="#FF5A3C"/>
<path d="M21.3753 31.1302C21.4332 31.1885 21.6492 31.4353 21.8521 31.6402C23.0357 32.9234 26.1262 35.0218 27.7429 35.664C27.9884 35.7665 28.6091 35.9846 28.9418 36C29.2592 36 29.5625 35.9262 29.8516 35.7808C30.2127 35.577 30.5007 35.2554 30.66 34.8764C30.7614 34.6143 30.9207 33.8267 30.9207 33.8124C31.0789 32.9521 31.165 31.5531 31.165 30.0066C31.165 28.535 31.0789 27.1933 30.949 26.3187C30.9349 26.3033 30.7756 25.3262 30.6021 24.9914C30.2847 24.3789 29.664 24 28.9996 24H28.9418C28.5087 24.0143 27.5989 24.3943 27.5989 24.4076C26.0684 25.0498 23.051 27.0468 21.8379 28.3742C21.8379 28.3742 21.4953 28.7156 21.347 28.9282C21.1157 29.2344 21.0001 29.6134 21.0001 29.9923C21.0001 30.4153 21.1299 30.8085 21.3753 31.1302Z" fill="#FF5A3C"/>
</g>
</svg>
" đây là sgv mũi tên bên trái 
còn cuối bên phải "<svg width="114" height="117" viewBox="0 0 114 117" fill="none" xmlns="http://www.w3.org/2000/svg">
<g filter="url(#filter0_d_2_255)">
<circle cx="57" cy="30" r="30" fill="#FF5A3C"/>
</g>
<path opacity="0.4" d="M53.2025 31.1903L49.5033 31.5175C48.6731 31.5175 48 30.8378 48 29.9996C48 29.1613 48.6731 28.4817 49.5033 28.4817L53.2025 28.8088C53.8537 28.8088 54.3817 29.3419 54.3817 29.9996C54.3817 30.6583 53.8537 31.1903 53.2025 31.1903Z" fill="#FDFDFD"/>
<path d="M65.6247 31.1302C65.5668 31.1885 65.3508 31.4353 65.1479 31.6402C63.9643 32.9234 60.8738 35.0218 59.2571 35.664C59.0116 35.7665 58.3909 35.9846 58.0582 36C57.7408 36 57.4375 35.9262 57.1484 35.7808C56.7873 35.577 56.4993 35.2554 56.34 34.8764C56.2386 34.6143 56.0793 33.8267 56.0793 33.8124C55.9211 32.9521 55.835 31.5531 55.835 30.0066C55.835 28.535 55.9211 27.1933 56.051 26.3187C56.0651 26.3033 56.2244 25.3262 56.3979 24.9914C56.7153 24.3789 57.336 24 58.0004 24H58.0582C58.4913 24.0143 59.4011 24.3943 59.4011 24.4076C60.9316 25.0498 63.949 27.0468 65.1621 28.3742C65.1621 28.3742 65.5047 28.7156 65.653 28.9282C65.8843 29.2344 65.9999 29.6134 65.9999 29.9923C65.9999 30.4153 65.8701 30.8085 65.6247 31.1302Z" fill="#FDFDFD"/>
<defs>
<filter id="filter0_d_2_255" x="0" y="0" width="114" height="117" filterUnits="userSpaceOnUse" color-interpolation-filters="sRGB">
<feFlood flood-opacity="0" result="BackgroundImageFix"/>
<feColorMatrix in="SourceAlpha" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0" result="hardAlpha"/>
<feMorphology radius="8" operator="erode" in="SourceAlpha" result="effect1_dropShadow_2_255"/>
<feOffset dy="30"/>
<feGaussianBlur stdDeviation="17.5"/>
<feColorMatrix type="matrix" values="0 0 0 0 0.980392 0 0 0 0 0.701961 0 0 0 0 0.247059 0 0 0 0.15 0"/>
<feBlend mode="normal" in2="BackgroundImageFix" result="effect1_dropShadow_2_255"/>
<feBlend mode="normal" in="SourceGraphic" in2="effect1_dropShadow_2_255" result="shape"/>
</filter>
</defs>
</svg>
" đây là sgv của mũi tên bên phải 
cuối cùng là group nằm giữa 2 mũi tên này tỏng group này chia thành 2 bên trái phải 
-bên trái sẽ có 2 tấm hình chữ nhật tấm đầu tiên màu #FF5A3C nằm dưới , tấm tiếp theo màu #C4C4C4 nằm đè lên và hơi lệch lên trên 50px và sang phải 50px 
-bên phải là đàu tiên là icon "<svg width="40" height="27" viewBox="0 0 40 27" fill="none" xmlns="http://www.w3.org/2000/svg">
<g opacity="0.5">
<path d="M23.8318 23.625C25.3894 25.875 27.8505 27 31.2149 27C33.8318 27 35.9501 26.3007 37.5701 24.902C39.19 23.4426 40 21.527 40 19.1554C40 16.6622 39.2523 14.7466 37.757 13.4088C36.2617 12.0101 34.2679 11.3108 31.7757 11.3108C28.8473 11.3108 26.5732 12.2534 24.9533 14.1385C24.8287 13.7128 24.7664 13.0439 24.7664 12.1318C24.7664 10.9763 24.9221 9.97297 25.2336 9.12162C25.7321 7.60135 26.6044 6.1723 27.8505 4.83446C29.1589 3.43581 30.623 2.37162 32.243 1.64189L31.4019 0C28.162 1.45946 25.7009 3.52702 24.0187 6.2027C22.3364 8.87838 21.4953 11.7973 21.4953 14.9595C21.4953 16.7838 21.7134 18.4561 22.1495 19.9763C22.5857 21.4966 23.1464 22.7128 23.8318 23.625Z" fill="#FF5A3C"/>
<path d="M2.33645 23.625C3.89408 25.875 6.35514 27 9.71963 27C12.3364 27 14.4548 26.3007 16.0748 24.902C17.6947 23.4426 18.5047 21.527 18.5047 19.1554C18.5047 16.6622 17.757 14.7466 16.2617 13.4088C14.7664 12.0101 12.7726 11.3108 10.2804 11.3108C7.35202 11.3108 5.07788 12.2534 3.45794 14.1385C3.33333 13.7128 3.27103 13.0439 3.27103 12.1318C3.27103 10.9763 3.42679 9.97297 3.73832 9.12162C4.23676 7.60135 5.10903 6.1723 6.35514 4.83446C7.66355 3.43581 9.12772 2.37162 10.7477 1.64189L9.90654 0C6.66667 1.45946 4.20561 3.52702 2.52336 6.2027C0.841121 8.87838 0 11.7973 0 14.9595C0 16.7838 0.218069 18.4561 0.654206 19.9763C1.09034 21.4966 1.65109 22.7128 2.33645 23.625Z" fill="#FF5A3C"/>
</g>
</svg>
"
xuống dưới là "We make sure you have a fine distance with the sickness. We make you never lose hope. We make sure you have with the sickness." màu #071C1F có thuộc tính khoảng cách giữa các dongf giúp t 
xuống dưới là <svg width="144" height="23" viewBox="0 0 144 23" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M17.6392 14.5607L19.4155 23L11.9995 18.6897V12.7141L17.6392 14.5607Z" fill="#FEE25D"/>
<path d="M19.4155 23L17.6392 14.5607L11.9995 12.7141L19.4155 23Z" fill="#FAC030"/>
<path d="M11.9995 18.6897L4.5835 23L6.35981 14.5607L11.9995 12.7141V18.6897Z" fill="#FFF277"/>
<path d="M4.5835 23L11.9995 18.6897V12.7141L4.5835 23Z" fill="#FED835"/>
<path d="M15.4865 7.87964L24.0004 8.78515L17.6407 14.5606L12.001 12.714L15.4865 7.87964Z" fill="#FED839"/>
<path d="M17.6397 14.5607L23.9994 8.78528L12 12.7141L17.6397 14.5607Z" fill="#FAA922"/>
<path d="M6.35967 14.5606L0 8.78515L8.51384 7.87964L11.9994 12.714L6.35967 14.5606Z" fill="#FDF5A3"/>
<path d="M0 8.78528L6.35967 14.5607L11.9994 12.7141L0 8.78528Z" fill="#FBDA37"/>
<path d="M11.9997 0L15.4852 7.8797L11.9997 12.7141L8.51416 7.8797L11.9997 0Z" fill="#FEF278"/>
<path d="M15.485 7.8797L11.9995 0V12.7141L15.485 7.8797Z" fill="#FCC02C"/>
<path d="M47.6392 14.5607L49.4155 23L41.9995 18.6897V12.7141L47.6392 14.5607Z" fill="#FEE25D"/>
<path d="M49.4155 23L47.6392 14.5607L41.9995 12.7141L49.4155 23Z" fill="#FAC030"/>
<path d="M41.9995 18.6897L34.5835 23L36.3598 14.5607L41.9995 12.7141V18.6897Z" fill="#FFF277"/>
<path d="M34.5835 23L41.9995 18.6897V12.7141L34.5835 23Z" fill="#FED835"/>
<path d="M45.4865 7.87964L54.0004 8.78515L47.6407 14.5606L42.001 12.714L45.4865 7.87964Z" fill="#FED839"/>
<path d="M47.6397 14.5607L53.9994 8.78528L42 12.7141L47.6397 14.5607Z" fill="#FAA922"/>
<path d="M36.3597 14.5606L30 8.78515L38.5138 7.87964L41.9994 12.714L36.3597 14.5606Z" fill="#FDF5A3"/>
<path d="M30 8.78528L36.3597 14.5607L41.9994 12.7141L30 8.78528Z" fill="#FBDA37"/>
<path d="M41.9997 0L45.4852 7.8797L41.9997 12.7141L38.5142 7.8797L41.9997 0Z" fill="#FEF278"/>
<path d="M45.485 7.8797L41.9995 0V12.7141L45.485 7.8797Z" fill="#FCC02C"/>
<path d="M77.6392 14.5607L79.4155 23L71.9995 18.6897V12.7141L77.6392 14.5607Z" fill="#FEE25D"/>
<path d="M79.4155 23L77.6392 14.5607L71.9995 12.7141L79.4155 23Z" fill="#FAC030"/>
<path d="M71.9995 18.6897L64.5835 23L66.3598 14.5607L71.9995 12.7141V18.6897Z" fill="#FFF277"/>
<path d="M64.5835 23L71.9995 18.6897V12.7141L64.5835 23Z" fill="#FED835"/>
<path d="M75.4865 7.87964L84.0004 8.78515L77.6407 14.5606L72.001 12.714L75.4865 7.87964Z" fill="#FED839"/>
<path d="M77.6397 14.5607L83.9994 8.78528L72 12.7141L77.6397 14.5607Z" fill="#FAA922"/>
<path d="M66.3597 14.5606L60 8.78515L68.5138 7.87964L71.9994 12.714L66.3597 14.5606Z" fill="#FDF5A3"/>
<path d="M60 8.78528L66.3597 14.5607L71.9994 12.7141L60 8.78528Z" fill="#FBDA37"/>
<path d="M71.9997 0L75.4852 7.8797L71.9997 12.7141L68.5142 7.8797L71.9997 0Z" fill="#FEF278"/>
<path d="M75.485 7.8797L71.9995 0V12.7141L75.485 7.8797Z" fill="#FCC02C"/>
<path d="M107.639 14.5607L109.416 23L102 18.6897V12.7141L107.639 14.5607Z" fill="#FEE25D"/>
<path d="M109.416 23L107.639 14.5607L102 12.7141L109.416 23Z" fill="#FAC030"/>
<path d="M102 18.6897L94.5835 23L96.3598 14.5607L102 12.7141V18.6897Z" fill="#FFF277"/>
<path d="M94.5835 23L102 18.6897V12.7141L94.5835 23Z" fill="#FED835"/>
<path d="M105.487 7.87964L114 8.78515L107.641 14.5606L102.001 12.714L105.487 7.87964Z" fill="#FED839"/>
<path d="M107.64 14.5607L113.999 8.78528L102 12.7141L107.64 14.5607Z" fill="#FAA922"/>
<path d="M96.3597 14.5606L90 8.78515L98.5138 7.87964L101.999 12.714L96.3597 14.5606Z" fill="#FDF5A3"/>
<path d="M90 8.78528L96.3597 14.5607L101.999 12.7141L90 8.78528Z" fill="#FBDA37"/>
<path d="M102 0L105.485 7.8797L102 12.7141L98.5142 7.8797L102 0Z" fill="#FEF278"/>
<path d="M105.485 7.8797L102 0V12.7141L105.485 7.8797Z" fill="#FCC02C"/>
<path d="M137.639 14.5607L139.416 23L132 18.6897V12.7141L137.639 14.5607Z" fill="#FEE25D"/>
<path d="M139.416 23L137.639 14.5607L132 12.7141L139.416 23Z" fill="#FAC030"/>
<path d="M132 18.6897L124.583 23L126.36 14.5607L132 12.7141V18.6897Z" fill="#FFF277"/>
<path d="M124.583 23L132 18.6897V12.7141L124.583 23Z" fill="#FED835"/>
<path d="M135.487 7.87964L144 8.78515L137.641 14.5606L132.001 12.714L135.487 7.87964Z" fill="#FED839"/>
<path d="M137.64 14.5607L143.999 8.78528L132 12.7141L137.64 14.5607Z" fill="#FAA922"/>
<path d="M126.36 14.5606L120 8.78515L128.514 7.87964L131.999 12.714L126.36 14.5606Z" fill="#FDF5A3"/>
<path d="M120 8.78528L126.36 14.5607L131.999 12.7141L120 8.78528Z" fill="#FBDA37"/>
<path d="M132 0L135.485 7.8797L132 12.7141L128.514 7.8797L132 0Z" fill="#FEF278"/>
<path d="M135.485 7.8797L132 0V12.7141L135.485 7.8797Z" fill="#FCC02C"/>
</svg>
"
xuống dưới là text tên người "Yunus Seyhan"
dưới là desc cho tên người "#6D7781" "Postgraduate Student"


----
footer
background màu 171B2A , bên dưới cùng có 1 đường kẻ ngang cao cở 20px 
toàn bộ content đều nằm trung tâm 
1 bắt đầu từ bên trái qua là logo "<svg width="147" height="35" viewBox="0 0 147 35" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M56.3578 16.3466C56.3578 17.8586 55.5178 18.8426 53.6458 18.8426H50.8378V13.9226H53.6458C55.5178 13.9226 56.3578 14.8586 56.3578 16.3466ZM47.4778 11.1386V27.8906H50.8378V21.3626H52.4218L56.1178 27.8906H60.0058L55.9978 21.0986C58.6858 20.3786 59.8138 18.3146 59.8138 16.2746C59.8138 13.4666 57.7978 11.1386 53.7658 11.1386H47.4778ZM68.5648 17.1386C70.2928 17.1386 71.6848 18.2426 71.7328 19.9946H65.4208C65.6848 18.1706 66.9568 17.1386 68.5648 17.1386ZM74.8768 23.7146H71.2528C70.8208 24.6026 70.0288 25.3226 68.5888 25.3226C66.9088 25.3226 65.5648 24.2186 65.3968 22.2506H75.1168C75.1888 21.8186 75.2128 21.3866 75.2128 20.9546C75.2128 16.9946 72.5008 14.3786 68.6608 14.3786C64.7248 14.3786 61.9888 17.0426 61.9888 21.2426C61.9888 25.4186 64.7968 28.1066 68.6608 28.1066C71.9488 28.1066 74.1568 26.1626 74.8768 23.7146ZM76.8013 21.1946C76.8013 25.3466 79.4893 28.1066 82.8493 28.1066C84.9613 28.1066 86.4733 27.0986 87.2653 25.9466V27.8906H90.6493V14.5946H87.2653V16.4906C86.4733 15.3866 85.0093 14.3786 82.8733 14.3786C79.4893 14.3786 76.8013 17.0426 76.8013 21.1946ZM87.2653 21.2426C87.2653 23.7626 85.5853 25.1546 83.7373 25.1546C81.9373 25.1546 80.2333 23.7146 80.2333 21.1946C80.2333 18.6746 81.9373 17.3306 83.7373 17.3306C85.5853 17.3306 87.2653 18.7226 87.2653 21.2426ZM103.243 27.8906H106.603V20.0906C106.603 16.4186 104.395 14.4026 101.299 14.4026C99.5949 14.4026 98.1549 15.1226 97.2909 16.2506V14.5946H93.9309V27.8906H97.2909V20.5466C97.2909 18.4106 98.4669 17.2586 100.291 17.2586C102.067 17.2586 103.243 18.4106 103.243 20.5466V27.8906ZM110.326 23.7626C110.326 26.8106 112.03 27.8906 114.574 27.8906H116.686V25.0586H115.126C114.07 25.0586 113.71 24.6746 113.71 23.7866V17.3546H116.686V14.5946H113.71V11.3066H110.326V14.5946H108.742V17.3546H110.326V23.7626ZM124.767 23.8826L121.335 14.5946H117.567L122.895 27.5546L120.015 34.1786H123.591L131.823 14.5946H128.247L124.767 23.8826Z" fill="white"/>
<path d="M137.162 26.0906C137.162 24.9866 136.298 24.1226 135.122 24.1226C133.898 24.1226 133.034 24.9866 133.034 26.0906C133.034 27.1946 133.898 28.0586 135.122 28.0586C136.298 28.0586 137.162 27.1946 137.162 26.0906Z" fill="#FF5A3C"/>
<path d="M36.9209 13.6005L20.0727 0.433506C19.3332 -0.144523 18.2181 -0.14446 17.4788 0.433443L0.630604 13.6006C0.0382148 14.0636 -0.157464 14.7769 0.131947 15.4178C0.421431 16.0588 1.12626 16.4729 1.92767 16.4729H4.61862V29.6652C4.61862 30.1883 5.1131 30.6124 5.72294 30.6124H14.9578C15.5677 30.6124 16.0621 30.1884 16.0621 29.6652V21.6552H21.4897V29.6653C21.4897 30.1884 21.9841 30.6125 22.594 30.6125H31.8284C32.4383 30.6125 32.9327 30.1884 32.9327 29.6653V16.4729H35.6242C36.4255 16.4729 37.1304 16.0587 37.4199 15.4178C37.709 14.7768 37.5133 14.0636 36.9209 13.6005Z" fill="#FF5A3C"/>
<path d="M32.6424 1.89062H25.2261L33.7467 8.53559V2.83771C33.7467 2.31466 33.2523 1.89062 32.6424 1.89062Z" fill="#FF5A3C"/>
</svg>
" text tô đậm màu trắng "Company"   "Contact"   "More"       "Head Office"     
bên dưới logo là text "With over 1 million homes for sale available on the website."
bên dưới text này là <svg width="136" height="36" viewBox="0 0 136 36" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect x="100.5" y="0.5" width="35" height="35" rx="3.5" stroke="#FF5A3C"/>
<path d="M124.22 14.2647C124.139 14.1729 124.008 14.1498 123.901 14.2064C123.834 14.2416 123.708 14.2878 123.559 14.3334C123.747 14.0762 123.899 13.7882 123.965 13.5293C123.994 13.4177 123.952 13.3001 123.86 13.2336C123.768 13.1677 123.646 13.1677 123.554 13.2336C123.409 13.3375 122.71 13.6497 122.268 13.7508C121.27 12.8511 120.107 12.7577 118.899 13.4831C117.917 14.0729 117.703 15.2721 117.745 16.0031C115.497 15.7805 114.1 14.5593 113.313 13.5485C113.258 13.4776 113.169 13.4403 113.086 13.4458C112.999 13.4524 112.919 13.5024 112.875 13.5799C112.503 14.2257 112.4 14.9396 112.577 15.6447C112.675 16.0295 112.845 16.3686 113.042 16.6434C112.947 16.5956 112.856 16.5357 112.77 16.4642C112.691 16.3972 112.58 16.3845 112.487 16.429C112.394 16.4747 112.334 16.5714 112.334 16.6775C112.334 17.8882 113.071 18.6962 113.758 19.1183C113.647 19.1045 113.531 19.0792 113.414 19.0424C113.314 19.0111 113.205 19.0424 113.135 19.1238C113.066 19.2046 113.049 19.32 113.093 19.4184C113.479 20.2972 114.211 20.9017 115.117 21.121C114.326 21.5986 113.267 21.8328 112.298 21.7179C112.172 21.6998 112.053 21.7817 112.013 21.9059C111.974 22.0301 112.025 22.1664 112.136 22.2301C113.607 23.0793 114.936 23.3827 116.085 23.3827C117.757 23.3827 119.047 22.7407 119.833 22.2038C121.95 20.7583 123.27 18.163 123.086 15.841C123.426 15.5832 123.933 15.1072 124.248 14.5955C124.313 14.4922 124.301 14.3559 124.22 14.2647Z" fill="#FF5A3C"/>
<rect x="50.5" y="0.5" width="35" height="35" rx="3.5" stroke="#FF5A3C"/>
<path d="M70.0932 14.0208H71.7016C71.8495 14.0208 71.9696 13.9076 71.9696 13.7682V12.2526C71.9696 12.1132 71.8495 12 71.7016 12H70.0932C68.4677 12 67.1445 13.2463 67.1445 14.7786V16.5468H65.2681C65.1201 16.5468 65 16.6599 65 16.7994V18.3149C65 18.4544 65.1201 18.5675 65.2681 18.5675H67.1445V23.8721C67.1445 24.0115 67.2646 24.1247 67.4126 24.1247H69.0209C69.1689 24.1247 69.289 24.0115 69.289 23.8721V18.5675H71.1655C71.2807 18.5675 71.3831 18.4978 71.4201 18.3948L71.9562 16.8792C71.9836 16.8024 71.9696 16.7175 71.9192 16.6513C71.8683 16.5857 71.7879 16.5468 71.7016 16.5468H69.289V14.7786C69.289 14.3608 69.6498 14.0208 70.0932 14.0208Z" fill="#FF5A3C"/>
<rect x="0.5" y="0.5" width="35" height="35" rx="3.5" stroke="#FF5A3C"/>
<path d="M13.4835 14.9671C14.3029 14.9671 14.9671 14.3029 14.9671 13.4835C14.9671 12.6642 14.3029 12 13.4835 12C12.6642 12 12 12.6642 12 13.4835C12 14.3029 12.6642 14.9671 13.4835 14.9671Z" fill="#FF5A3C"/>
<path d="M14.7198 15.958H12.2473C12.1108 15.958 12 16.0688 12 16.2053V23.623C12 23.7595 12.1108 23.8703 12.2473 23.8703H14.7198C14.8563 23.8703 14.9671 23.7595 14.9671 23.623V16.2053C14.9671 16.0688 14.8563 15.958 14.7198 15.958Z" fill="#FF5A3C"/>
<path d="M22.088 15.5464C21.0313 15.1844 19.7094 15.5024 18.9167 16.0726C18.8895 15.9662 18.7926 15.8871 18.6774 15.8871H16.2048C16.0683 15.8871 15.9575 15.9979 15.9575 16.1344V23.5521C15.9575 23.6886 16.0683 23.7994 16.2048 23.7994H18.6774C18.8138 23.7994 18.9246 23.6886 18.9246 23.5521V18.2212C19.3242 17.8771 19.839 17.7673 20.2603 17.9463C20.6688 18.1189 20.9027 18.5402 20.9027 19.1015V23.5521C20.9027 23.6886 21.0135 23.7994 21.1499 23.7994H23.6225C23.759 23.7994 23.8698 23.6886 23.8698 23.5521V18.6035C23.8416 16.5715 22.8857 15.8194 22.088 15.5464Z" fill="#FF5A3C"/>
</svg>

bên dưới company là b
 About                       
Careers
Mobile
Blog
How we work?
ên dưới Contact là
Help/FAQ
Press
Affiliates
Propert owners
Partners
bên dưới more là 
Land fees
Property
Law tips
Nadges
Privacy
bên dưới head office thì có text "Xilliams Corner Wine © 2017. 1112 A Market St # Ste B22, Charlottesville, CA 45565"
bên dưới nữa thì có News letter "Enter your email address" 1 icon <svg width="24" height="17" viewBox="0 0 24 17" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M21.5 0.5H2.5C1.39543 0.5 0.5 1.39543 0.5 2.5V14.5C0.5 15.6046 1.39543 16.5 2.5 16.5H21.5C22.6046 16.5 23.5 15.6046 23.5 14.5V2.5C23.5 1.39543 22.6046 0.5 21.5 0.5Z" stroke="#FF5A3C" stroke-linecap="round" stroke-linejoin="round"/>
<path d="M22.9109 1.08203L11.9999 10L1.08887 1.08203" stroke="#FF5A3C" stroke-linecap="round" stroke-linejoin="round"/>
</svg>

cách biệt với mấy phần trên bên dưới có 1 dòng như sau 
email@gmail.com (gạch dòng) (123) 456-7890(gạch dòng) cách thêm 1 đoạn thì shows text nhỏ "© 2021 Aeyman Megha All rights reserved."

toàn bộ bố ục sẽ được nằm trong hình 


trong group header-hero
tiếp đến tạo cho t 1 group 
bố cục chạy từ trái sang phải 
đầu tiên là SVG "<svg width="178" height="74" viewBox="0 0 178 74" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M27.5077 43.126C27.2077 43.126 26.9737 43.042 26.8057 42.874C26.6497 42.706 26.5717 42.472 26.5717 42.172V31.264C26.5717 30.952 26.6557 30.718 26.8237 30.562C26.9917 30.394 27.2257 30.31 27.5257 30.31H31.8277C33.1957 30.31 34.2517 30.634 34.9957 31.282C35.7397 31.93 36.1117 32.848 36.1117 34.036C36.1117 34.804 35.9437 35.464 35.6077 36.016C35.2717 36.568 34.7797 36.988 34.1317 37.276C33.4957 37.564 32.7277 37.708 31.8277 37.708L31.9897 37.456H32.4577C32.9377 37.456 33.3517 37.576 33.6997 37.816C34.0597 38.056 34.3837 38.44 34.6717 38.968L36.2197 41.848C36.3397 42.064 36.3937 42.274 36.3817 42.478C36.3817 42.67 36.3097 42.826 36.1657 42.946C36.0337 43.066 35.8417 43.126 35.5897 43.126C35.3257 43.126 35.1097 43.072 34.9417 42.964C34.7857 42.844 34.6417 42.67 34.5097 42.442L32.6197 38.95C32.3677 38.482 32.0797 38.17 31.7557 38.014C31.4317 37.846 31.0057 37.762 30.4777 37.762H28.4437V42.172C28.4437 42.472 28.3657 42.706 28.2097 42.874C28.0537 43.042 27.8197 43.126 27.5077 43.126ZM28.4437 36.358H31.5217C32.4337 36.358 33.1237 36.166 33.5917 35.782C34.0597 35.398 34.2937 34.828 34.2937 34.072C34.2937 33.328 34.0597 32.764 33.5917 32.38C33.1237 31.996 32.4337 31.804 31.5217 31.804H28.4437V36.358ZM42.1964 43.162C41.2364 43.162 40.4084 42.982 39.7124 42.622C39.0284 42.25 38.4944 41.728 38.1104 41.056C37.7384 40.372 37.5524 39.562 37.5524 38.626C37.5524 37.714 37.7384 36.916 38.1104 36.232C38.4824 35.548 38.9924 35.014 39.6404 34.63C40.2884 34.246 41.0264 34.054 41.8544 34.054C42.4664 34.054 43.0124 34.156 43.4924 34.36C43.9724 34.552 44.3804 34.84 44.7164 35.224C45.0644 35.596 45.3224 36.052 45.4904 36.592C45.6704 37.132 45.7604 37.738 45.7604 38.41C45.7604 38.614 45.7004 38.77 45.5804 38.878C45.4604 38.974 45.2804 39.022 45.0404 39.022H38.9924V37.906H44.5364L44.2304 38.158C44.2304 37.558 44.1404 37.048 43.9604 36.628C43.7924 36.208 43.5344 35.89 43.1864 35.674C42.8504 35.446 42.4304 35.332 41.9264 35.332C41.3624 35.332 40.8824 35.464 40.4864 35.728C40.1024 35.992 39.8084 36.358 39.6044 36.826C39.4004 37.294 39.2984 37.84 39.2984 38.464V38.572C39.2984 39.628 39.5444 40.426 40.0364 40.966C40.5404 41.494 41.2664 41.758 42.2144 41.758C42.5744 41.758 42.9524 41.71 43.3484 41.614C43.7564 41.518 44.1404 41.356 44.5004 41.128C44.7044 41.008 44.8844 40.954 45.0404 40.966C45.2084 40.978 45.3404 41.032 45.4364 41.128C45.5444 41.224 45.6104 41.344 45.6344 41.488C45.6584 41.632 45.6344 41.782 45.5624 41.938C45.4904 42.082 45.3644 42.214 45.1844 42.334C44.7764 42.61 44.3024 42.82 43.7624 42.964C43.2224 43.096 42.7004 43.162 42.1964 43.162ZM50.2804 43.162C49.6684 43.162 49.1164 43.042 48.6244 42.802C48.1444 42.562 47.7664 42.238 47.4904 41.83C47.2144 41.422 47.0764 40.96 47.0764 40.444C47.0764 39.796 47.2384 39.286 47.5624 38.914C47.8984 38.53 48.4444 38.26 49.2004 38.104C49.9684 37.936 51.0004 37.852 52.2964 37.852H53.1424V38.968H52.3144C51.4504 38.968 50.7664 39.01 50.2624 39.094C49.7584 39.178 49.3984 39.322 49.1824 39.526C48.9784 39.718 48.8764 39.988 48.8764 40.336C48.8764 40.792 49.0324 41.164 49.3444 41.452C49.6564 41.728 50.0884 41.866 50.6404 41.866C51.0844 41.866 51.4744 41.764 51.8104 41.56C52.1464 41.344 52.4104 41.056 52.6024 40.696C52.8064 40.336 52.9084 39.922 52.9084 39.454V37.384C52.9084 36.7 52.7644 36.208 52.4764 35.908C52.1884 35.608 51.7144 35.458 51.0544 35.458C50.6704 35.458 50.2684 35.506 49.8484 35.602C49.4404 35.698 49.0144 35.86 48.5704 36.088C48.3664 36.184 48.1924 36.214 48.0484 36.178C47.9044 36.142 47.7904 36.064 47.7064 35.944C47.6224 35.812 47.5744 35.674 47.5624 35.53C47.5624 35.374 47.5984 35.224 47.6704 35.08C47.7544 34.936 47.8924 34.828 48.0844 34.756C48.6124 34.504 49.1344 34.324 49.6504 34.216C50.1664 34.108 50.6524 34.054 51.1084 34.054C51.9124 34.054 52.5724 34.18 53.0884 34.432C53.6164 34.684 54.0064 35.068 54.2584 35.584C54.5104 36.1 54.6364 36.766 54.6364 37.582V42.208C54.6364 42.496 54.5644 42.724 54.4204 42.892C54.2764 43.048 54.0664 43.126 53.7904 43.126C53.5264 43.126 53.3164 43.048 53.1604 42.892C53.0044 42.724 52.9264 42.496 52.9264 42.208V41.038H53.0884C52.9924 41.482 52.8124 41.866 52.5484 42.19C52.2964 42.502 51.9784 42.742 51.5944 42.91C51.2104 43.078 50.7724 43.162 50.2804 43.162ZM59.6963 43.162C58.7603 43.162 58.0523 42.892 57.5723 42.352C57.1043 41.8 56.8703 41.008 56.8703 39.976V31.102C56.8703 30.802 56.9483 30.574 57.1043 30.418C57.2603 30.262 57.4823 30.184 57.7703 30.184C58.0583 30.184 58.2803 30.262 58.4363 30.418C58.6043 30.574 58.6883 30.802 58.6883 31.102V39.868C58.6883 40.468 58.8083 40.918 59.0483 41.218C59.3003 41.506 59.6603 41.65 60.1283 41.65C60.2363 41.65 60.3323 41.65 60.4163 41.65C60.5003 41.638 60.5843 41.626 60.6683 41.614C60.8123 41.602 60.9143 41.644 60.9743 41.74C61.0343 41.824 61.0643 42.004 61.0643 42.28C61.0643 42.532 61.0103 42.73 60.9023 42.874C60.7943 43.006 60.6203 43.09 60.3803 43.126C60.2723 43.138 60.1583 43.144 60.0383 43.144C59.9183 43.156 59.8043 43.162 59.6963 43.162ZM67.7844 43C67.4604 43 67.2084 42.916 67.0284 42.748C66.8604 42.568 66.7764 42.316 66.7764 41.992V31.318C66.7764 30.994 66.8604 30.748 67.0284 30.58C67.2084 30.4 67.4604 30.31 67.7844 30.31H74.3544C74.6064 30.31 74.7984 30.376 74.9304 30.508C75.0624 30.628 75.1284 30.808 75.1284 31.048C75.1284 31.3 75.0624 31.492 74.9304 31.624C74.7984 31.756 74.6064 31.822 74.3544 31.822H68.5764V35.8H73.9584C74.2224 35.8 74.4144 35.866 74.5344 35.998C74.6664 36.13 74.7324 36.316 74.7324 36.556C74.7324 36.808 74.6664 37 74.5344 37.132C74.4144 37.252 74.2224 37.312 73.9584 37.312H68.5764V41.488H74.3544C74.6064 41.488 74.7984 41.554 74.9304 41.686C75.0624 41.818 75.1284 42.004 75.1284 42.244C75.1284 42.496 75.0624 42.688 74.9304 42.82C74.7984 42.94 74.6064 43 74.3544 43H67.7844ZM79.8805 43.162C79.3525 43.162 78.8065 43.102 78.2425 42.982C77.6905 42.862 77.1805 42.658 76.7125 42.37C76.5565 42.262 76.4485 42.142 76.3885 42.01C76.3285 41.878 76.3045 41.746 76.3165 41.614C76.3405 41.47 76.3945 41.35 76.4785 41.254C76.5745 41.146 76.6885 41.08 76.8205 41.056C76.9645 41.032 77.1145 41.062 77.2705 41.146C77.7385 41.41 78.1885 41.596 78.6205 41.704C79.0525 41.8 79.4785 41.848 79.8985 41.848C80.5345 41.848 81.0145 41.734 81.3385 41.506C81.6625 41.278 81.8245 40.972 81.8245 40.588C81.8245 40.276 81.7165 40.036 81.5005 39.868C81.2845 39.688 80.9605 39.55 80.5285 39.454L78.8185 39.112C78.0745 38.956 77.5105 38.68 77.1265 38.284C76.7425 37.888 76.5505 37.384 76.5505 36.772C76.5505 36.22 76.7005 35.74 77.0005 35.332C77.3005 34.924 77.7205 34.612 78.2605 34.396C78.8005 34.168 79.4245 34.054 80.1325 34.054C80.6605 34.054 81.1585 34.12 81.6265 34.252C82.0945 34.384 82.5265 34.582 82.9225 34.846C83.0785 34.93 83.1805 35.044 83.2285 35.188C83.2765 35.32 83.2825 35.452 83.2465 35.584C83.2225 35.716 83.1625 35.836 83.0665 35.944C82.9705 36.04 82.8505 36.1 82.7065 36.124C82.5745 36.136 82.4245 36.1 82.2565 36.016C81.8965 35.788 81.5365 35.626 81.1765 35.53C80.8285 35.434 80.4805 35.386 80.1325 35.386C79.4965 35.386 79.0165 35.506 78.6925 35.746C78.3805 35.974 78.2245 36.286 78.2245 36.682C78.2245 36.982 78.3205 37.228 78.5125 37.42C78.7045 37.612 79.0045 37.75 79.4125 37.834L81.1225 38.176C81.9025 38.332 82.4905 38.596 82.8865 38.968C83.2945 39.34 83.4985 39.844 83.4985 40.48C83.4985 41.308 83.1685 41.962 82.5085 42.442C81.8485 42.922 80.9725 43.162 79.8805 43.162ZM88.9074 43.162C88.1874 43.162 87.5814 43.036 87.0894 42.784C86.5974 42.532 86.2314 42.16 85.9914 41.668C85.7514 41.176 85.6314 40.576 85.6314 39.868V35.62H84.5514C84.3114 35.62 84.1254 35.56 83.9934 35.44C83.8614 35.308 83.7954 35.134 83.7954 34.918C83.7954 34.69 83.8614 34.516 83.9934 34.396C84.1254 34.276 84.3114 34.216 84.5514 34.216H85.6314V32.362C85.6314 32.062 85.7094 31.834 85.8654 31.678C86.0334 31.522 86.2614 31.444 86.5494 31.444C86.8374 31.444 87.0594 31.522 87.2154 31.678C87.3714 31.834 87.4494 32.062 87.4494 32.362V34.216H89.5554C89.7954 34.216 89.9814 34.276 90.1134 34.396C90.2454 34.516 90.3114 34.69 90.3114 34.918C90.3114 35.134 90.2454 35.308 90.1134 35.44C89.9814 35.56 89.7954 35.62 89.5554 35.62H87.4494V39.724C87.4494 40.36 87.5814 40.84 87.8454 41.164C88.1214 41.488 88.5654 41.65 89.1774 41.65C89.3934 41.65 89.5794 41.632 89.7354 41.596C89.9034 41.548 90.0414 41.518 90.1494 41.506C90.2814 41.506 90.3894 41.554 90.4734 41.65C90.5574 41.734 90.5994 41.902 90.5994 42.154C90.5994 42.334 90.5634 42.502 90.4914 42.658C90.4314 42.814 90.3174 42.916 90.1494 42.964C90.0054 43.012 89.8074 43.054 89.5554 43.09C89.3154 43.138 89.0994 43.162 88.9074 43.162ZM94.2756 43.162C93.6636 43.162 93.1116 43.042 92.6196 42.802C92.1396 42.562 91.7616 42.238 91.4856 41.83C91.2096 41.422 91.0716 40.96 91.0716 40.444C91.0716 39.796 91.2336 39.286 91.5576 38.914C91.8936 38.53 92.4396 38.26 93.1956 38.104C93.9636 37.936 94.9956 37.852 96.2916 37.852H97.1376V38.968H96.3096C95.4456 38.968 94.7616 39.01 94.2576 39.094C93.7536 39.178 93.3936 39.322 93.1776 39.526C92.9736 39.718 92.8716 39.988 92.8716 40.336C92.8716 40.792 93.0276 41.164 93.3396 41.452C93.6516 41.728 94.0836 41.866 94.6356 41.866C95.0796 41.866 95.4696 41.764 95.8056 41.56C96.1416 41.344 96.4056 41.056 96.5976 40.696C96.8016 40.336 96.9036 39.922 96.9036 39.454V37.384C96.9036 36.7 96.7596 36.208 96.4716 35.908C96.1836 35.608 95.7096 35.458 95.0496 35.458C94.6656 35.458 94.2636 35.506 93.8436 35.602C93.4356 35.698 93.0096 35.86 92.5656 36.088C92.3616 36.184 92.1876 36.214 92.0436 36.178C91.8996 36.142 91.7856 36.064 91.7016 35.944C91.6176 35.812 91.5696 35.674 91.5576 35.53C91.5576 35.374 91.5936 35.224 91.6656 35.08C91.7496 34.936 91.8876 34.828 92.0796 34.756C92.6076 34.504 93.1296 34.324 93.6456 34.216C94.1616 34.108 94.6476 34.054 95.1036 34.054C95.9076 34.054 96.5676 34.18 97.0836 34.432C97.6116 34.684 98.0016 35.068 98.2536 35.584C98.5056 36.1 98.6316 36.766 98.6316 37.582V42.208C98.6316 42.496 98.5596 42.724 98.4156 42.892C98.2716 43.048 98.0616 43.126 97.7856 43.126C97.5216 43.126 97.3116 43.048 97.1556 42.892C96.9996 42.724 96.9216 42.496 96.9216 42.208V41.038H97.0836C96.9876 41.482 96.8076 41.866 96.5436 42.19C96.2916 42.502 95.9736 42.742 95.5896 42.91C95.2056 43.078 94.7676 43.162 94.2756 43.162ZM104.61 43.162C103.89 43.162 103.284 43.036 102.792 42.784C102.3 42.532 101.934 42.16 101.694 41.668C101.454 41.176 101.334 40.576 101.334 39.868V35.62H100.254C100.014 35.62 99.8276 35.56 99.6956 35.44C99.5636 35.308 99.4976 35.134 99.4976 34.918C99.4976 34.69 99.5636 34.516 99.6956 34.396C99.8276 34.276 100.014 34.216 100.254 34.216H101.334V32.362C101.334 32.062 101.412 31.834 101.568 31.678C101.736 31.522 101.964 31.444 102.252 31.444C102.54 31.444 102.762 31.522 102.918 31.678C103.074 31.834 103.152 32.062 103.152 32.362V34.216H105.258C105.498 34.216 105.684 34.276 105.816 34.396C105.948 34.516 106.014 34.69 106.014 34.918C106.014 35.134 105.948 35.308 105.816 35.44C105.684 35.56 105.498 35.62 105.258 35.62H103.152V39.724C103.152 40.36 103.284 40.84 103.548 41.164C103.824 41.488 104.268 41.65 104.88 41.65C105.096 41.65 105.282 41.632 105.438 41.596C105.606 41.548 105.744 41.518 105.852 41.506C105.984 41.506 106.092 41.554 106.176 41.65C106.26 41.734 106.302 41.902 106.302 42.154C106.302 42.334 106.266 42.502 106.194 42.658C106.134 42.814 106.02 42.916 105.852 42.964C105.708 43.012 105.51 43.054 105.258 43.09C105.018 43.138 104.802 43.162 104.61 43.162ZM111.204 43.162C110.244 43.162 109.416 42.982 108.72 42.622C108.036 42.25 107.502 41.728 107.118 41.056C106.746 40.372 106.56 39.562 106.56 38.626C106.56 37.714 106.746 36.916 107.118 36.232C107.49 35.548 108 35.014 108.648 34.63C109.296 34.246 110.034 34.054 110.862 34.054C111.474 34.054 112.02 34.156 112.5 34.36C112.98 34.552 113.388 34.84 113.724 35.224C114.072 35.596 114.33 36.052 114.498 36.592C114.678 37.132 114.768 37.738 114.768 38.41C114.768 38.614 114.708 38.77 114.588 38.878C114.468 38.974 114.288 39.022 114.048 39.022H108V37.906H113.544L113.238 38.158C113.238 37.558 113.148 37.048 112.968 36.628C112.8 36.208 112.542 35.89 112.194 35.674C111.858 35.446 111.438 35.332 110.934 35.332C110.37 35.332 109.89 35.464 109.494 35.728C109.11 35.992 108.816 36.358 108.612 36.826C108.408 37.294 108.306 37.84 108.306 38.464V38.572C108.306 39.628 108.552 40.426 109.044 40.966C109.548 41.494 110.274 41.758 111.222 41.758C111.582 41.758 111.96 41.71 112.356 41.614C112.764 41.518 113.148 41.356 113.508 41.128C113.712 41.008 113.892 40.954 114.048 40.966C114.216 40.978 114.348 41.032 114.444 41.128C114.552 41.224 114.618 41.344 114.642 41.488C114.666 41.632 114.642 41.782 114.57 41.938C114.498 42.082 114.372 42.214 114.192 42.334C113.784 42.61 113.31 42.82 112.77 42.964C112.23 43.096 111.708 43.162 111.204 43.162ZM123.764 43.162C123.152 43.162 122.6 43.042 122.108 42.802C121.628 42.562 121.25 42.238 120.974 41.83C120.698 41.422 120.56 40.96 120.56 40.444C120.56 39.796 120.722 39.286 121.046 38.914C121.382 38.53 121.928 38.26 122.684 38.104C123.452 37.936 124.484 37.852 125.78 37.852H126.626V38.968H125.798C124.934 38.968 124.25 39.01 123.746 39.094C123.242 39.178 122.882 39.322 122.666 39.526C122.462 39.718 122.36 39.988 122.36 40.336C122.36 40.792 122.516 41.164 122.828 41.452C123.14 41.728 123.572 41.866 124.124 41.866C124.568 41.866 124.958 41.764 125.294 41.56C125.63 41.344 125.894 41.056 126.086 40.696C126.29 40.336 126.392 39.922 126.392 39.454V37.384C126.392 36.7 126.248 36.208 125.96 35.908C125.672 35.608 125.198 35.458 124.538 35.458C124.154 35.458 123.752 35.506 123.332 35.602C122.924 35.698 122.498 35.86 122.054 36.088C121.85 36.184 121.676 36.214 121.532 36.178C121.388 36.142 121.274 36.064 121.19 35.944C121.106 35.812 121.058 35.674 121.046 35.53C121.046 35.374 121.082 35.224 121.154 35.08C121.238 34.936 121.376 34.828 121.568 34.756C122.096 34.504 122.618 34.324 123.134 34.216C123.65 34.108 124.136 34.054 124.592 34.054C125.396 34.054 126.056 34.18 126.572 34.432C127.1 34.684 127.49 35.068 127.742 35.584C127.994 36.1 128.12 36.766 128.12 37.582V42.208C128.12 42.496 128.048 42.724 127.904 42.892C127.76 43.048 127.55 43.126 127.274 43.126C127.01 43.126 126.8 43.048 126.644 42.892C126.488 42.724 126.41 42.496 126.41 42.208V41.038H126.572C126.476 41.482 126.296 41.866 126.032 42.19C125.78 42.502 125.462 42.742 125.078 42.91C124.694 43.078 124.256 43.162 123.764 43.162ZM134.332 46.402C133.684 46.402 133.054 46.336 132.442 46.204C131.842 46.072 131.296 45.856 130.804 45.556C130.624 45.46 130.504 45.34 130.444 45.196C130.384 45.064 130.366 44.926 130.39 44.782C130.426 44.638 130.492 44.512 130.588 44.404C130.684 44.296 130.798 44.224 130.93 44.188C131.074 44.152 131.224 44.176 131.38 44.26C131.908 44.548 132.406 44.74 132.874 44.836C133.354 44.944 133.798 44.998 134.206 44.998C135.046 44.998 135.676 44.782 136.096 44.35C136.516 43.93 136.726 43.306 136.726 42.478V40.642H136.888C136.708 41.302 136.33 41.824 135.754 42.208C135.178 42.592 134.512 42.784 133.756 42.784C132.964 42.784 132.274 42.604 131.686 42.244C131.098 41.872 130.642 41.362 130.318 40.714C129.994 40.054 129.832 39.286 129.832 38.41C129.832 37.75 129.922 37.156 130.102 36.628C130.294 36.1 130.558 35.644 130.894 35.26C131.242 34.876 131.656 34.582 132.136 34.378C132.628 34.162 133.168 34.054 133.756 34.054C134.524 34.054 135.19 34.246 135.754 34.63C136.33 35.014 136.702 35.536 136.87 36.196L136.69 36.502V35.008C136.69 34.708 136.768 34.48 136.924 34.324C137.092 34.168 137.314 34.09 137.59 34.09C137.878 34.09 138.1 34.168 138.256 34.324C138.412 34.48 138.49 34.708 138.49 35.008V42.262C138.49 43.63 138.136 44.662 137.428 45.358C136.72 46.054 135.688 46.402 134.332 46.402ZM134.188 41.362C134.716 41.362 135.166 41.242 135.538 41.002C135.91 40.762 136.198 40.42 136.402 39.976C136.606 39.532 136.708 39.01 136.708 38.41C136.708 37.51 136.48 36.796 136.024 36.268C135.58 35.74 134.968 35.476 134.188 35.476C133.672 35.476 133.228 35.596 132.856 35.836C132.484 36.076 132.19 36.418 131.974 36.862C131.77 37.294 131.668 37.81 131.668 38.41C131.668 39.322 131.896 40.042 132.352 40.57C132.808 41.098 133.42 41.362 134.188 41.362ZM144.893 43.162C143.933 43.162 143.105 42.982 142.409 42.622C141.725 42.25 141.191 41.728 140.807 41.056C140.435 40.372 140.249 39.562 140.249 38.626C140.249 37.714 140.435 36.916 140.807 36.232C141.179 35.548 141.689 35.014 142.337 34.63C142.985 34.246 143.723 34.054 144.551 34.054C145.163 34.054 145.709 34.156 146.189 34.36C146.669 34.552 147.077 34.84 147.413 35.224C147.761 35.596 148.019 36.052 148.187 36.592C148.367 37.132 148.457 37.738 148.457 38.41C148.457 38.614 148.397 38.77 148.277 38.878C148.157 38.974 147.977 39.022 147.737 39.022H141.689V37.906H147.233L146.927 38.158C146.927 37.558 146.837 37.048 146.657 36.628C146.489 36.208 146.231 35.89 145.883 35.674C145.547 35.446 145.127 35.332 144.623 35.332C144.059 35.332 143.579 35.464 143.183 35.728C142.799 35.992 142.505 36.358 142.301 36.826C142.097 37.294 141.995 37.84 141.995 38.464V38.572C141.995 39.628 142.241 40.426 142.733 40.966C143.237 41.494 143.963 41.758 144.911 41.758C145.271 41.758 145.649 41.71 146.045 41.614C146.453 41.518 146.837 41.356 147.197 41.128C147.401 41.008 147.581 40.954 147.737 40.966C147.905 40.978 148.037 41.032 148.133 41.128C148.241 41.224 148.307 41.344 148.331 41.488C148.355 41.632 148.331 41.782 148.259 41.938C148.187 42.082 148.061 42.214 147.881 42.334C147.473 42.61 146.999 42.82 146.459 42.964C145.919 43.096 145.397 43.162 144.893 43.162ZM151.069 43.126C150.781 43.126 150.559 43.048 150.403 42.892C150.247 42.724 150.169 42.496 150.169 42.208V35.008C150.169 34.708 150.247 34.48 150.403 34.324C150.559 34.168 150.775 34.09 151.051 34.09C151.339 34.09 151.555 34.168 151.699 34.324C151.855 34.48 151.933 34.708 151.933 35.008V36.412L151.735 36.088C151.999 35.416 152.413 34.912 152.977 34.576C153.541 34.228 154.189 34.054 154.921 34.054C155.617 34.054 156.193 34.186 156.649 34.45C157.117 34.702 157.465 35.092 157.693 35.62C157.921 36.136 158.035 36.79 158.035 37.582V42.208C158.035 42.496 157.957 42.724 157.801 42.892C157.645 43.048 157.423 43.126 157.135 43.126C156.835 43.126 156.607 43.048 156.451 42.892C156.295 42.724 156.217 42.496 156.217 42.208V37.69C156.217 36.934 156.067 36.382 155.767 36.034C155.479 35.686 155.023 35.512 154.399 35.512C153.667 35.512 153.079 35.74 152.635 36.196C152.203 36.652 151.987 37.264 151.987 38.032V42.208C151.987 42.82 151.681 43.126 151.069 43.126ZM164.14 43.162C163.24 43.162 162.46 42.976 161.8 42.604C161.152 42.22 160.648 41.686 160.288 41.002C159.928 40.306 159.748 39.49 159.748 38.554C159.748 37.858 159.85 37.234 160.054 36.682C160.258 36.118 160.546 35.644 160.918 35.26C161.302 34.876 161.764 34.582 162.304 34.378C162.856 34.162 163.468 34.054 164.14 34.054C164.56 34.054 164.998 34.12 165.454 34.252C165.922 34.372 166.354 34.576 166.75 34.864C166.906 34.96 167.002 35.08 167.038 35.224C167.086 35.356 167.092 35.494 167.056 35.638C167.032 35.782 166.966 35.908 166.858 36.016C166.762 36.112 166.642 36.172 166.498 36.196C166.354 36.208 166.198 36.166 166.03 36.07C165.742 35.866 165.448 35.722 165.148 35.638C164.848 35.542 164.56 35.494 164.284 35.494C163.852 35.494 163.468 35.566 163.132 35.71C162.808 35.842 162.532 36.04 162.304 36.304C162.076 36.556 161.902 36.874 161.782 37.258C161.674 37.642 161.62 38.08 161.62 38.572C161.62 39.556 161.848 40.33 162.304 40.894C162.772 41.446 163.432 41.722 164.284 41.722C164.56 41.722 164.848 41.68 165.148 41.596C165.448 41.512 165.742 41.368 166.03 41.164C166.198 41.068 166.354 41.032 166.498 41.056C166.642 41.08 166.756 41.146 166.84 41.254C166.936 41.35 166.996 41.47 167.02 41.614C167.056 41.746 167.05 41.884 167.002 42.028C166.954 42.172 166.852 42.292 166.696 42.388C166.312 42.664 165.892 42.862 165.436 42.982C164.992 43.102 164.56 43.162 164.14 43.162ZM170.578 46.366C170.362 46.366 170.182 46.306 170.038 46.186C169.906 46.078 169.828 45.928 169.804 45.736C169.792 45.556 169.828 45.358 169.912 45.142L171.136 42.388V43.162L167.77 35.332C167.686 35.116 167.656 34.912 167.68 34.72C167.704 34.528 167.794 34.378 167.95 34.27C168.106 34.15 168.316 34.09 168.58 34.09C168.808 34.09 168.988 34.144 169.12 34.252C169.252 34.36 169.372 34.546 169.48 34.81L172.198 41.524H171.694L174.448 34.81C174.556 34.534 174.682 34.348 174.826 34.252C174.97 34.144 175.168 34.09 175.42 34.09C175.636 34.09 175.804 34.15 175.924 34.27C176.056 34.378 176.134 34.528 176.158 34.72C176.194 34.9 176.164 35.098 176.068 35.314L171.568 45.664C171.448 45.94 171.31 46.126 171.154 46.222C171.01 46.318 170.818 46.366 170.578 46.366Z" fill="#071C1F"/>
<path fill-rule="evenodd" clip-rule="evenodd" d="M8.04869 27.587C8.54703 27.3102 9.15298 27.3102 9.65131 27.587L16.8513 31.587C17.3751 31.878 17.7 32.4302 17.7 33.0294V40.9703C17.7 41.5695 17.3751 42.1216 16.8513 42.4126L9.65131 46.4126C9.15298 46.6895 8.54703 46.6895 8.04869 46.4126L0.848688 42.4126C0.32487 42.1216 0 41.5695 0 40.9703V33.0294C0 32.4302 0.324872 31.878 0.848689 31.587L8.04869 27.587ZM8.92285 28.8983C8.87754 28.8731 8.82246 28.8731 8.77715 28.8983L1.57715 32.8983C1.52953 32.9247 1.5 32.9749 1.5 33.0294V40.9703C1.5 41.0247 1.52953 41.0749 1.57715 41.1014L8.77715 45.1014C8.82246 45.1266 8.87754 45.1266 8.92285 45.1014L16.1228 41.1014C16.1705 41.0749 16.2 41.0247 16.2 40.9703V33.0294C16.2 32.9749 16.1705 32.9247 16.1228 32.8983L8.92285 28.8983Z" fill="#FF5A3C"/>
<path fill-rule="evenodd" clip-rule="evenodd" d="M4.1 36.9998C4.1 34.3765 6.22665 32.2498 8.85 32.2498C11.4734 32.2498 13.6 34.3765 13.6 36.9998C13.6 39.6232 11.4734 41.7498 8.85 41.7498C6.22665 41.7498 4.1 39.6232 4.1 36.9998ZM8.85 33.7498C7.05507 33.7498 5.6 35.2049 5.6 36.9998C5.6 38.7948 7.05507 40.2498 8.85 40.2498C10.6449 40.2498 12.1 38.7948 12.1 36.9998C12.1 35.2049 10.6449 33.7498 8.85 33.7498Z" fill="#FF5A3C"/>
</svg>
"
xuống dưới là title"Find the best Real 
Estate on your 
country ." thuộc tính "/* Find the best Real Estate on your country . */

position: absolute;
width: 575px;
height: 222px;
left: 238.35px;
top: 354.7px;

font-family: 'Poppins';
font-style: normal;
font-weight: 700;
font-size: 64px;
line-height: 74px;
/* or 116% */
letter-spacing: -0.015em;

color: #071C1F;

"
xuống dòng sẽ là  descripton "With over 1 million homes for sale available on the website, Renting can match you with a house." /* With over 1 million homes for sale available on the website, Renting can match you with a house. */

position: absolute;
width: 443px;
height: 56px;
left: 242.66px;
top: 607.64px;

font-family: 'Nunito';
font-style: normal;
font-weight: 400;
font-size: 18px;
line-height: 28px;
/* or 156% */
letter-spacing: -0.01em;

color: #9EABB2;

xuống dưới là 1 cái button chứa svg"<svg width="210" height="58" viewBox="0 0 210 58" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect width="210" height="58" rx="10" fill="#FF5A3C"/>
<path d="M171 24L176 29L171 34" stroke="#FFFAFB" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
<path d="M36.3619 34.128C35.5512 34.128 34.7779 34.016 34.0419 33.792C33.3165 33.568 32.7352 33.2587 32.2979 32.864C32.0952 32.6933 31.9939 32.4747 31.9939 32.208C31.9939 32.016 32.0472 31.856 32.1539 31.728C32.2605 31.5893 32.3885 31.52 32.5379 31.52C32.6872 31.52 32.8685 31.5893 33.0819 31.728C34.0312 32.432 35.1139 32.784 36.3299 32.784C37.1832 32.784 37.8392 32.624 38.2979 32.304C38.7565 31.984 38.9859 31.5253 38.9859 30.928C38.9859 30.4587 38.7725 30.1067 38.3459 29.872C37.9192 29.6373 37.2365 29.4133 36.2979 29.2C35.4019 29.008 34.6659 28.7893 34.0899 28.544C33.5139 28.2987 33.0605 27.968 32.7299 27.552C32.4099 27.1253 32.2499 26.5867 32.2499 25.936C32.2499 25.2853 32.4259 24.7093 32.7779 24.208C33.1405 23.696 33.6419 23.3013 34.2819 23.024C34.9219 22.736 35.6525 22.592 36.4739 22.592C37.2312 22.592 37.9299 22.6987 38.5699 22.912C39.2099 23.1253 39.7539 23.44 40.2019 23.856C40.4152 24.0373 40.5219 24.256 40.5219 24.512C40.5219 24.6933 40.4632 24.8533 40.3459 24.992C40.2392 25.1307 40.1112 25.2 39.9619 25.2C39.8232 25.2 39.6472 25.1307 39.4339 24.992C38.9432 24.6187 38.4792 24.352 38.0419 24.192C37.6152 24.0213 37.0979 23.936 36.4899 23.936C35.6685 23.936 35.0285 24.1067 34.5699 24.448C34.1112 24.7787 33.8819 25.2427 33.8819 25.84C33.8819 26.352 34.0845 26.7413 34.4899 27.008C34.8952 27.264 35.5459 27.4987 36.4419 27.712C37.3805 27.9253 38.1379 28.1493 38.7139 28.384C39.3005 28.608 39.7645 28.9227 40.1059 29.328C40.4579 29.7227 40.6339 30.2347 40.6339 30.864C40.6339 31.504 40.4525 32.0747 40.0899 32.576C39.7379 33.0667 39.2365 33.4507 38.5859 33.728C37.9459 33.9947 37.2045 34.128 36.3619 34.128ZM46.059 32.848C46.2937 32.8693 46.459 32.9333 46.555 33.04C46.6617 33.136 46.715 33.2747 46.715 33.456C46.715 33.6693 46.6297 33.8347 46.459 33.952C46.299 34.0587 46.059 34.1013 45.739 34.08L45.307 34.048C44.443 33.984 43.7977 33.7227 43.371 33.264C42.9443 32.7947 42.731 32.1067 42.731 31.2V27.44H41.771C41.3017 27.44 41.067 27.232 41.067 26.816C41.067 26.624 41.1257 26.4747 41.243 26.368C41.371 26.2507 41.547 26.192 41.771 26.192H42.731V24.544C42.731 24.2987 42.8003 24.1067 42.939 23.968C43.0883 23.8293 43.2857 23.76 43.531 23.76C43.7763 23.76 43.9737 23.8293 44.123 23.968C44.2723 24.1067 44.347 24.2987 44.347 24.544V26.192H45.931C46.155 26.192 46.3257 26.2507 46.443 26.368C46.571 26.4747 46.635 26.624 46.635 26.816C46.635 27.0187 46.571 27.1733 46.443 27.28C46.3257 27.3867 46.155 27.44 45.931 27.44H44.347V31.312C44.347 31.8133 44.4483 32.1813 44.651 32.416C44.8643 32.6507 45.1843 32.784 45.611 32.816L46.059 32.848ZM50.9956 26C52.0303 26 52.7983 26.2613 53.2996 26.784C53.8116 27.3067 54.0676 28.1013 54.0676 29.168V33.312C54.0676 33.5573 53.9983 33.7493 53.8596 33.888C53.721 34.016 53.529 34.08 53.2836 34.08C53.049 34.08 52.8623 34.0107 52.7236 33.872C52.585 33.7333 52.5156 33.5467 52.5156 33.312V32.72C52.313 33.168 52.009 33.5147 51.6036 33.76C51.209 33.9947 50.745 34.112 50.2116 34.112C49.6996 34.112 49.2303 34.0107 48.8036 33.808C48.377 33.5947 48.041 33.3013 47.7956 32.928C47.561 32.5547 47.4436 32.1387 47.4436 31.68C47.4436 31.1147 47.5876 30.672 47.8756 30.352C48.1743 30.0213 48.6596 29.7867 49.3316 29.648C50.0143 29.5093 50.9476 29.44 52.1316 29.44H52.4996V28.976C52.4996 28.3787 52.377 27.9467 52.1316 27.68C51.8863 27.4133 51.4916 27.28 50.9476 27.28C50.5743 27.28 50.2223 27.328 49.8916 27.424C49.561 27.52 49.1983 27.6587 48.8036 27.84C48.5156 28 48.313 28.08 48.1956 28.08C48.0356 28.08 47.9023 28.0213 47.7956 27.904C47.6996 27.7867 47.6516 27.6373 47.6516 27.456C47.6516 27.296 47.6943 27.1573 47.7796 27.04C47.8756 26.912 48.025 26.7893 48.2276 26.672C48.601 26.4693 49.0383 26.3093 49.5396 26.192C50.041 26.064 50.5263 26 50.9956 26ZM50.4996 32.912C51.0863 32.912 51.5663 32.7147 51.9396 32.32C52.313 31.9147 52.4996 31.3973 52.4996 30.768V30.352H52.2116C51.3796 30.352 50.7396 30.3893 50.2916 30.464C49.8436 30.5387 49.5236 30.6667 49.3316 30.848C49.1396 31.0187 49.0436 31.2693 49.0436 31.6C49.0436 31.984 49.1823 32.2987 49.4596 32.544C49.737 32.7893 50.0836 32.912 50.4996 32.912ZM60.2141 26.032C60.7261 26 60.9821 26.2187 60.9821 26.688C60.9821 26.9227 60.9235 27.0987 60.8061 27.216C60.6888 27.3333 60.4861 27.4027 60.1981 27.424L59.7181 27.472C59.0461 27.536 58.5448 27.7707 58.2141 28.176C57.8941 28.5813 57.7341 29.072 57.7341 29.648V33.312C57.7341 33.568 57.6595 33.76 57.5101 33.888C57.3608 34.016 57.1688 34.08 56.9341 34.08C56.6995 34.08 56.5021 34.016 56.3421 33.888C56.1928 33.76 56.1181 33.568 56.1181 33.312V26.8C56.1181 26.5547 56.1928 26.368 56.3421 26.24C56.5021 26.1013 56.6995 26.032 56.9341 26.032C57.1475 26.032 57.3235 26.1013 57.4621 26.24C57.6115 26.368 57.6861 26.5493 57.6861 26.784V27.552C57.8995 27.0827 58.2088 26.7253 58.6141 26.48C59.0195 26.2347 59.4781 26.0907 59.9901 26.048L60.2141 26.032ZM66.3134 32.848C66.548 32.8693 66.7134 32.9333 66.8094 33.04C66.916 33.136 66.9694 33.2747 66.9694 33.456C66.9694 33.6693 66.884 33.8347 66.7134 33.952C66.5534 34.0587 66.3134 34.1013 65.9934 34.08L65.5614 34.048C64.6974 33.984 64.052 33.7227 63.6254 33.264C63.1987 32.7947 62.9854 32.1067 62.9854 31.2V27.44H62.0254C61.556 27.44 61.3214 27.232 61.3214 26.816C61.3214 26.624 61.38 26.4747 61.4974 26.368C61.6254 26.2507 61.8014 26.192 62.0254 26.192H62.9854V24.544C62.9854 24.2987 63.0547 24.1067 63.1934 23.968C63.3427 23.8293 63.54 23.76 63.7854 23.76C64.0307 23.76 64.228 23.8293 64.3774 23.968C64.5267 24.1067 64.6014 24.2987 64.6014 24.544V26.192H66.1854C66.4094 26.192 66.58 26.2507 66.6974 26.368C66.8254 26.4747 66.8894 26.624 66.8894 26.816C66.8894 27.0187 66.8254 27.1733 66.6974 27.28C66.58 27.3867 66.4094 27.44 66.1854 27.44H64.6014V31.312C64.6014 31.8133 64.7027 32.1813 64.9054 32.416C65.1187 32.6507 65.4387 32.784 65.8654 32.816L66.3134 32.848ZM80.9887 26C82.7381 26 83.6127 27.0507 83.6127 29.152V33.312C83.6127 33.5573 83.5381 33.7493 83.3887 33.888C83.2394 34.016 83.0421 34.08 82.7967 34.08C82.5621 34.08 82.3701 34.016 82.2207 33.888C82.0714 33.7493 81.9967 33.5573 81.9967 33.312V29.168C81.9967 28.5173 81.8794 28.048 81.6447 27.76C81.4101 27.4613 81.0421 27.312 80.5407 27.312C79.9541 27.312 79.4901 27.5147 79.1487 27.92C78.8074 28.3147 78.6367 28.8587 78.6367 29.552V33.312C78.6367 33.5573 78.5621 33.7493 78.4127 33.888C78.2634 34.016 78.0661 34.08 77.8207 34.08C77.5861 34.08 77.3941 34.016 77.2447 33.888C77.0954 33.7493 77.0207 33.5573 77.0207 33.312V29.168C77.0207 28.5173 76.9034 28.048 76.6687 27.76C76.4341 27.4613 76.0661 27.312 75.5647 27.312C74.9781 27.312 74.5087 27.5147 74.1567 27.92C73.8154 28.3147 73.6447 28.8587 73.6447 29.552V33.312C73.6447 33.5573 73.5701 33.7493 73.4207 33.888C73.2714 34.016 73.0794 34.08 72.8447 34.08C72.6101 34.08 72.4127 34.016 72.2527 33.888C72.1034 33.7493 72.0287 33.5573 72.0287 33.312V26.8C72.0287 26.5653 72.1087 26.3787 72.2687 26.24C72.4287 26.1013 72.6207 26.032 72.8447 26.032C73.0687 26.032 73.2501 26.1013 73.3887 26.24C73.5381 26.368 73.6127 26.5493 73.6127 26.784V27.376C73.8474 26.928 74.1727 26.5867 74.5887 26.352C75.0047 26.1173 75.4847 26 76.0287 26C76.6261 26 77.1167 26.1227 77.5007 26.368C77.8954 26.6133 78.1887 26.992 78.3807 27.504C78.6154 27.0453 78.9621 26.6827 79.4207 26.416C79.8794 26.1387 80.4021 26 80.9887 26ZM91.7776 32.032C91.927 32.032 92.0496 32.0907 92.1456 32.208C92.2416 32.3253 92.2896 32.4747 92.2896 32.656C92.2896 32.9653 92.0976 33.2267 91.7136 33.44C91.3403 33.6533 90.9296 33.8187 90.4816 33.936C90.0443 34.0533 89.623 34.112 89.2176 34.112C87.9803 34.112 87.0043 33.7547 86.2896 33.04C85.575 32.3147 85.2176 31.328 85.2176 30.08C85.2176 29.28 85.3723 28.5707 85.6816 27.952C86.0016 27.3333 86.4443 26.8533 87.0096 26.512C87.5856 26.1707 88.2363 26 88.9616 26C90.007 26 90.8336 26.336 91.4416 27.008C92.0496 27.68 92.3536 28.5867 92.3536 29.728C92.3536 30.1547 92.1616 30.368 91.7776 30.368H86.8336C86.9403 32.0213 87.735 32.848 89.2176 32.848C89.6123 32.848 89.9536 32.7947 90.2416 32.688C90.5296 32.5813 90.8336 32.4427 91.1536 32.272C91.1856 32.2507 91.271 32.208 91.4096 32.144C91.559 32.0693 91.6816 32.032 91.7776 32.032ZM88.9936 27.184C88.375 27.184 87.879 27.3813 87.5056 27.776C87.1323 28.1707 86.9083 28.7253 86.8336 29.44H90.9616C90.9296 28.7147 90.743 28.16 90.4016 27.776C90.071 27.3813 89.6016 27.184 88.9936 27.184ZM102.934 26C104.684 26 105.558 27.0507 105.558 29.152V33.312C105.558 33.5573 105.484 33.7493 105.334 33.888C105.185 34.016 104.988 34.08 104.742 34.08C104.508 34.08 104.316 34.016 104.166 33.888C104.017 33.7493 103.942 33.5573 103.942 33.312V29.168C103.942 28.5173 103.825 28.048 103.59 27.76C103.356 27.4613 102.988 27.312 102.486 27.312C101.9 27.312 101.436 27.5147 101.094 27.92C100.753 28.3147 100.582 28.8587 100.582 29.552V33.312C100.582 33.5573 100.508 33.7493 100.358 33.888C100.209 34.016 100.012 34.08 99.7664 34.08C99.5317 34.08 99.3397 34.016 99.1904 33.888C99.041 33.7493 98.9664 33.5573 98.9664 33.312V29.168C98.9664 28.5173 98.849 28.048 98.6144 27.76C98.3797 27.4613 98.0117 27.312 97.5104 27.312C96.9237 27.312 96.4544 27.5147 96.1024 27.92C95.761 28.3147 95.5904 28.8587 95.5904 29.552V33.312C95.5904 33.5573 95.5157 33.7493 95.3664 33.888C95.217 34.016 95.025 34.08 94.7904 34.08C94.5557 34.08 94.3584 34.016 94.1984 33.888C94.049 33.7493 93.9744 33.5573 93.9744 33.312V26.8C93.9744 26.5653 94.0544 26.3787 94.2144 26.24C94.3744 26.1013 94.5664 26.032 94.7904 26.032C95.0144 26.032 95.1957 26.1013 95.3344 26.24C95.4837 26.368 95.5584 26.5493 95.5584 26.784V27.376C95.793 26.928 96.1184 26.5867 96.5344 26.352C96.9504 26.1173 97.4304 26 97.9744 26C98.5717 26 99.0624 26.1227 99.4464 26.368C99.841 26.6133 100.134 26.992 100.326 27.504C100.561 27.0453 100.908 26.6827 101.366 26.416C101.825 26.1387 102.348 26 102.934 26ZM111.803 26C112.486 26 113.089 26.1653 113.611 26.496C114.134 26.8267 114.539 27.296 114.827 27.904C115.126 28.512 115.275 29.2213 115.275 30.032C115.275 30.832 115.126 31.5413 114.827 32.16C114.539 32.7787 114.129 33.2587 113.595 33.6C113.073 33.9413 112.475 34.112 111.803 34.112C111.217 34.112 110.699 33.9893 110.251 33.744C109.803 33.488 109.462 33.1253 109.227 32.656V33.296C109.227 33.5307 109.153 33.7227 109.003 33.872C108.865 34.0107 108.673 34.08 108.427 34.08C108.182 34.08 107.985 34.0107 107.835 33.872C107.686 33.7227 107.611 33.5307 107.611 33.296V23.408C107.611 23.1733 107.686 22.9867 107.835 22.848C107.995 22.7093 108.198 22.64 108.443 22.64C108.678 22.64 108.865 22.7093 109.003 22.848C109.153 22.976 109.227 23.152 109.227 23.376V27.472C109.462 27.0027 109.803 26.64 110.251 26.384C110.699 26.128 111.217 26 111.803 26ZM111.419 32.832C112.113 32.832 112.651 32.5867 113.035 32.096C113.43 31.6053 113.627 30.9173 113.627 30.032C113.627 29.1573 113.435 28.4853 113.051 28.016C112.667 27.536 112.123 27.296 111.419 27.296C110.715 27.296 110.171 27.536 109.787 28.016C109.414 28.496 109.227 29.1787 109.227 30.064C109.227 30.9493 109.414 31.632 109.787 32.112C110.171 32.592 110.715 32.832 111.419 32.832ZM123.016 32.032C123.166 32.032 123.288 32.0907 123.384 32.208C123.48 32.3253 123.528 32.4747 123.528 32.656C123.528 32.9653 123.336 33.2267 122.952 33.44C122.579 33.6533 122.168 33.8187 121.72 33.936C121.283 34.0533 120.862 34.112 120.456 34.112C119.219 34.112 118.243 33.7547 117.528 33.04C116.814 32.3147 116.456 31.328 116.456 30.08C116.456 29.28 116.611 28.5707 116.92 27.952C117.24 27.3333 117.683 26.8533 118.248 26.512C118.824 26.1707 119.475 26 120.2 26C121.246 26 122.072 26.336 122.68 27.008C123.288 27.68 123.592 28.5867 123.592 29.728C123.592 30.1547 123.4 30.368 123.016 30.368H118.072C118.179 32.0213 118.974 32.848 120.456 32.848C120.851 32.848 121.192 32.7947 121.48 32.688C121.768 32.5813 122.072 32.4427 122.392 32.272C122.424 32.2507 122.51 32.208 122.648 32.144C122.798 32.0693 122.92 32.032 123.016 32.032ZM120.232 27.184C119.614 27.184 119.118 27.3813 118.744 27.776C118.371 28.1707 118.147 28.7253 118.072 29.44H122.2C122.168 28.7147 121.982 28.16 121.64 27.776C121.31 27.3813 120.84 27.184 120.232 27.184ZM129.309 26.032C129.821 26 130.077 26.2187 130.077 26.688C130.077 26.9227 130.018 27.0987 129.901 27.216C129.784 27.3333 129.581 27.4027 129.293 27.424L128.813 27.472C128.141 27.536 127.64 27.7707 127.309 28.176C126.989 28.5813 126.829 29.072 126.829 29.648V33.312C126.829 33.568 126.754 33.76 126.605 33.888C126.456 34.016 126.264 34.08 126.029 34.08C125.794 34.08 125.597 34.016 125.437 33.888C125.288 33.76 125.213 33.568 125.213 33.312V26.8C125.213 26.5547 125.288 26.368 125.437 26.24C125.597 26.1013 125.794 26.032 126.029 26.032C126.242 26.032 126.418 26.1013 126.557 26.24C126.706 26.368 126.781 26.5493 126.781 26.784V27.552C126.994 27.0827 127.304 26.7253 127.709 26.48C128.114 26.2347 128.573 26.0907 129.085 26.048L129.309 26.032ZM133.554 34.112C132.466 34.112 131.576 33.888 130.882 33.44C130.69 33.3227 130.552 33.2 130.466 33.072C130.392 32.944 130.354 32.8 130.354 32.64C130.354 32.4693 130.402 32.3253 130.498 32.208C130.594 32.0907 130.717 32.032 130.866 32.032C131.005 32.032 131.224 32.1173 131.522 32.288C131.842 32.4587 132.152 32.5973 132.45 32.704C132.76 32.8107 133.144 32.864 133.602 32.864C134.114 32.864 134.514 32.7733 134.802 32.592C135.09 32.4107 135.234 32.1547 135.234 31.824C135.234 31.6107 135.176 31.44 135.058 31.312C134.952 31.184 134.76 31.072 134.482 30.976C134.205 30.8693 133.794 30.7573 133.25 30.64C132.312 30.4373 131.634 30.1653 131.218 29.824C130.813 29.472 130.61 28.9973 130.61 28.4C130.61 27.9413 130.744 27.5307 131.01 27.168C131.277 26.7947 131.645 26.5067 132.114 26.304C132.584 26.1013 133.117 26 133.714 26C134.141 26 134.557 26.0587 134.962 26.176C135.368 26.2827 135.725 26.4427 136.034 26.656C136.386 26.8907 136.562 27.1627 136.562 27.472C136.562 27.6427 136.509 27.7867 136.402 27.904C136.306 28.0213 136.189 28.08 136.05 28.08C135.954 28.08 135.858 28.0587 135.762 28.016C135.666 27.9733 135.538 27.904 135.378 27.808C135.09 27.6373 134.818 27.504 134.562 27.408C134.317 27.312 134.008 27.264 133.634 27.264C133.186 27.264 132.824 27.36 132.546 27.552C132.28 27.744 132.146 28.0053 132.146 28.336C132.146 28.6347 132.269 28.8693 132.514 29.04C132.77 29.2 133.245 29.3547 133.938 29.504C134.653 29.6533 135.213 29.824 135.618 30.016C136.024 30.208 136.312 30.448 136.482 30.736C136.664 31.0133 136.754 31.3707 136.754 31.808C136.754 32.5013 136.461 33.0613 135.874 33.488C135.298 33.904 134.525 34.112 133.554 34.112ZM142.617 26C144.473 26 145.401 27.0507 145.401 29.152V33.312C145.401 33.5467 145.326 33.7333 145.177 33.872C145.028 34.0107 144.83 34.08 144.585 34.08C144.34 34.08 144.142 34.0107 143.993 33.872C143.854 33.7333 143.785 33.5467 143.785 33.312V29.168C143.785 28.528 143.652 28.0587 143.385 27.76C143.129 27.4613 142.724 27.312 142.169 27.312C141.518 27.312 140.996 27.5147 140.601 27.92C140.206 28.3253 140.009 28.8693 140.009 29.552V33.312C140.009 33.5467 139.934 33.7333 139.785 33.872C139.646 34.0107 139.454 34.08 139.209 34.08C138.964 34.08 138.766 34.0107 138.617 33.872C138.468 33.7333 138.393 33.5467 138.393 33.312V23.408C138.393 23.1733 138.468 22.9867 138.617 22.848C138.777 22.7093 138.98 22.64 139.225 22.64C139.46 22.64 139.646 22.7093 139.785 22.848C139.934 22.976 140.009 23.152 140.009 23.376V27.376C140.276 26.928 140.633 26.5867 141.081 26.352C141.529 26.1173 142.041 26 142.617 26ZM148.268 34.08C148.033 34.08 147.836 34.016 147.676 33.888C147.527 33.76 147.452 33.568 147.452 33.312V26.816C147.452 26.56 147.527 26.368 147.676 26.24C147.836 26.1013 148.033 26.032 148.268 26.032C148.503 26.032 148.695 26.1013 148.844 26.24C148.993 26.368 149.068 26.56 149.068 26.816V33.312C149.068 33.568 148.993 33.76 148.844 33.888C148.695 34.016 148.503 34.08 148.268 34.08ZM148.268 24.464C147.959 24.464 147.713 24.3787 147.532 24.208C147.351 24.0373 147.26 23.8133 147.26 23.536C147.26 23.2587 147.351 23.04 147.532 22.88C147.713 22.7093 147.959 22.624 148.268 22.624C148.567 22.624 148.807 22.7093 148.988 22.88C149.18 23.04 149.276 23.2587 149.276 23.536C149.276 23.8133 149.185 24.0373 149.004 24.208C148.823 24.3787 148.577 24.464 148.268 24.464ZM155.359 26C156.031 26 156.628 26.1707 157.151 26.512C157.684 26.8533 158.095 27.3333 158.383 27.952C158.682 28.5707 158.831 29.2853 158.831 30.096C158.831 30.896 158.687 31.6 158.399 32.208C158.111 32.816 157.7 33.2853 157.167 33.616C156.644 33.9467 156.042 34.112 155.359 34.112C154.772 34.112 154.255 33.9893 153.807 33.744C153.359 33.488 153.018 33.1253 152.783 32.656V36.224C152.783 36.448 152.708 36.624 152.559 36.752C152.42 36.8907 152.234 36.96 151.999 36.96C151.754 36.96 151.551 36.8907 151.391 36.752C151.242 36.6133 151.167 36.4267 151.167 36.192V26.816C151.167 26.5813 151.242 26.3947 151.391 26.256C151.54 26.1067 151.738 26.032 151.983 26.032C152.218 26.032 152.41 26.1067 152.559 26.256C152.708 26.3947 152.783 26.5813 152.783 26.816V27.472C153.018 27.0027 153.359 26.64 153.807 26.384C154.255 26.128 154.772 26 155.359 26ZM154.975 32.832C155.679 32.832 156.223 32.5973 156.607 32.128C156.991 31.648 157.183 30.9707 157.183 30.096C157.183 29.2107 156.986 28.5227 156.591 28.032C156.207 27.5413 155.668 27.296 154.975 27.296C154.271 27.296 153.727 27.536 153.343 28.016C152.97 28.496 152.783 29.1787 152.783 30.064C152.783 30.9493 152.97 31.632 153.343 32.112C153.727 32.592 154.271 32.832 154.975 32.832Z" fill="white"/>
</svg>
"
xuống dưới là svg"<svg width="418" height="80" viewBox="0 0 418 80" fill="none" xmlns="http://www.w3.org/2000/svg">
<rect x="202" y="20" width="88" height="60" fill="#C4C4C4"/>
<rect opacity="0.2" x="202" y="20" width="88" height="60" fill="black"/>
<path d="M215.16 35H216.3V28.05H215.16V31.03H211.89V28.05H210.75V35H211.89V31.96H215.16V35ZM224.421 31.51C224.421 29.43 222.851 27.96 220.871 27.96C218.911 27.96 217.321 29.43 217.321 31.51C217.321 33.6 218.911 35.07 220.871 35.07C222.851 35.07 224.421 33.6 224.421 31.51ZM218.491 31.51C218.491 29.94 219.491 28.96 220.871 28.96C222.251 28.96 223.251 29.94 223.251 31.51C223.251 33.08 222.251 34.08 220.871 34.08C219.491 34.08 218.491 33.08 218.491 31.51ZM225.433 32.46C225.433 34.23 226.673 35.07 228.133 35.07C229.583 35.07 230.863 34.23 230.863 32.46V28.05H229.723V32.48C229.723 33.56 229.113 34.07 228.143 34.07C227.183 34.07 226.573 33.56 226.573 32.48V28.05H225.433V32.46ZM236.937 33.03C236.937 30.49 233.257 31.47 233.257 29.9C233.257 29.23 233.767 28.91 234.427 28.93C235.147 28.95 235.557 29.38 235.597 29.85H236.857C236.757 28.66 235.817 27.96 234.487 27.96C233.067 27.96 232.097 28.72 232.097 29.94C232.097 32.5 235.787 31.41 235.787 33.09C235.787 33.68 235.337 34.11 234.537 34.11C233.747 34.11 233.347 33.65 233.297 33.08H232.077C232.077 34.31 233.147 35.07 234.537 35.07C236.087 35.07 236.937 34.07 236.937 33.03ZM242.022 28.04H238.182V35H242.022V34.07H239.322V31.94H241.722V31.01H239.322V28.97H242.022V28.04ZM245.654 29.51H246.764C246.834 29 247.204 28.52 248.004 28.52C248.784 28.52 249.194 28.94 249.194 29.57C249.194 30.35 248.564 30.65 247.534 30.66H247.264V31.6H247.524C248.714 31.6 249.334 31.93 249.334 32.89C249.334 33.57 248.914 34.09 248.064 34.09C247.204 34.09 246.704 33.57 246.654 32.89H245.554C245.624 34.32 246.694 35.04 248.074 35.04C249.594 35.04 250.414 34.16 250.414 33C250.414 31.99 249.924 31.36 249.164 31.13V31.09C249.734 30.9 250.284 30.31 250.284 29.44C250.284 28.38 249.494 27.54 248.044 27.54C246.714 27.54 245.734 28.25 245.654 29.51Z" fill="white"/>
<path d="M300 54H363" stroke="#EBEBEB" stroke-width="2" stroke-linecap="round"/>
<path d="M300 54H323" stroke="#071C1F" stroke-width="2" stroke-linecap="round"/>
<rect width="114" height="80" fill="#C4C4C4"/>
<rect opacity="0.2" width="114" height="80" fill="black"/>
<path d="M13.16 15H14.3V8.05H13.16V11.03H9.89V8.05H8.75V15H9.89V11.96H13.16V15ZM22.4208 11.51C22.4208 9.43 20.8508 7.96 18.8708 7.96C16.9108 7.96 15.3208 9.43 15.3208 11.51C15.3208 13.6 16.9108 15.07 18.8708 15.07C20.8508 15.07 22.4208 13.6 22.4208 11.51ZM16.4908 11.51C16.4908 9.94 17.4908 8.96 18.8708 8.96C20.2508 8.96 21.2508 9.94 21.2508 11.51C21.2508 13.08 20.2508 14.08 18.8708 14.08C17.4908 14.08 16.4908 13.08 16.4908 11.51ZM23.4326 12.46C23.4326 14.23 24.6726 15.07 26.1326 15.07C27.5826 15.07 28.8626 14.23 28.8626 12.46V8.05H27.7226V12.48C27.7226 13.56 27.1126 14.07 26.1426 14.07C25.1826 14.07 24.5726 13.56 24.5726 12.48V8.05H23.4326V12.46ZM34.9369 13.03C34.9369 10.49 31.2569 11.47 31.2569 9.9C31.2569 9.23 31.7669 8.91 32.4269 8.93C33.1469 8.95 33.5569 9.38 33.5969 9.85H34.8569C34.7569 8.66 33.8169 7.96 32.4869 7.96C31.0669 7.96 30.0969 8.72 30.0969 9.94C30.0969 12.5 33.7869 11.41 33.7869 13.09C33.7869 13.68 33.3369 14.11 32.5369 14.11C31.7469 14.11 31.3469 13.65 31.2969 13.08H30.0769C30.0769 14.31 31.1469 15.07 32.5369 15.07C34.0869 15.07 34.9369 14.07 34.9369 13.03ZM40.022 8.04H36.182V15H40.022V14.07H37.322V11.94H39.722V11.01H37.322V8.97H40.022V8.04ZM44.4538 15H45.6038V7.71H43.5238V8.75H44.4538V15Z" fill="white"/>
<path d="M375.76 55H378.06V40.42H373.9V42.5H375.76V55Z" fill="#071C1F"/>
<path opacity="0.8" d="M393.51 54.9H398.37V53.95H395.2C396.37 52.88 398.17 51.53 398.17 49.76C398.17 48.45 397.33 47.56 395.85 47.56C394.56 47.56 393.54 48.33 393.5 49.91H394.6C394.63 49.09 395.06 48.53 395.86 48.53C396.71 48.53 397.04 49.05 397.04 49.81C397.04 51.24 395.23 52.56 393.51 54.07V54.9Z" fill="#627193"/>
<path opacity="0.8" d="M412.58 49.51H413.69C413.76 49 414.13 48.52 414.93 48.52C415.71 48.52 416.12 48.94 416.12 49.57C416.12 50.35 415.49 50.65 414.46 50.66H414.19V51.6H414.45C415.64 51.6 416.26 51.93 416.26 52.89C416.26 53.57 415.84 54.09 414.99 54.09C414.13 54.09 413.63 53.57 413.58 52.89H412.48C412.55 54.32 413.62 55.04 415 55.04C416.52 55.04 417.34 54.16 417.34 53C417.34 51.99 416.85 51.36 416.09 51.13V51.09C416.66 50.9 417.21 50.31 417.21 49.44C417.21 48.38 416.42 47.54 414.97 47.54C413.64 47.54 412.66 48.25 412.58 49.51Z" fill="#627193"/>
<rect x="114" y="20" width="88" height="60" fill="#C4C4C4"/>
<path opacity="0.2" d="M114 20H202V80H114V20Z" fill="black"/>
<path d="M127.16 35H128.3V28.05H127.16V31.03H123.89V28.05H122.75V35H123.89V31.96H127.16V35ZM136.421 31.51C136.421 29.43 134.851 27.96 132.871 27.96C130.911 27.96 129.321 29.43 129.321 31.51C129.321 33.6 130.911 35.07 132.871 35.07C134.851 35.07 136.421 33.6 136.421 31.51ZM130.491 31.51C130.491 29.94 131.491 28.96 132.871 28.96C134.251 28.96 135.251 29.94 135.251 31.51C135.251 33.08 134.251 34.08 132.871 34.08C131.491 34.08 130.491 33.08 130.491 31.51ZM137.433 32.46C137.433 34.23 138.673 35.07 140.133 35.07C141.583 35.07 142.863 34.23 142.863 32.46V28.05H141.723V32.48C141.723 33.56 141.113 34.07 140.143 34.07C139.183 34.07 138.573 33.56 138.573 32.48V28.05H137.433V32.46ZM148.937 33.03C148.937 30.49 145.257 31.47 145.257 29.9C145.257 29.23 145.767 28.91 146.427 28.93C147.147 28.95 147.557 29.38 147.597 29.85H148.857C148.757 28.66 147.817 27.96 146.487 27.96C145.067 27.96 144.097 28.72 144.097 29.94C144.097 32.5 147.787 31.41 147.787 33.09C147.787 33.68 147.337 34.11 146.537 34.11C145.747 34.11 145.347 33.65 145.297 33.08H144.077C144.077 34.31 145.147 35.07 146.537 35.07C148.087 35.07 148.937 34.07 148.937 33.03ZM154.022 28.04H150.182V35H154.022V34.07H151.322V31.94H153.722V31.01H151.322V28.97H154.022V28.04ZM157.584 34.9H162.444V33.95H159.274C160.444 32.88 162.244 31.53 162.244 29.76C162.244 28.45 161.404 27.56 159.924 27.56C158.634 27.56 157.614 28.33 157.574 29.91H158.674C158.704 29.09 159.134 28.53 159.934 28.53C160.784 28.53 161.114 29.05 161.114 29.81C161.114 31.24 159.304 32.56 157.584 34.07V34.9Z" fill="white"/>
</svg>
"
lưu ý nhưng phần này là những thẻ con trên trong 1 css lớn , và từng item đều có các chỉ số về chỉnh chiều dài chiều cao , ngoài ra còn có cái padding từng cái để t tuỳ ý tuỳ tình khoảng cách từ item này tới item tiếp theo