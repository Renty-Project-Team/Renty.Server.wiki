```mermaid
erDiagram
  users {
    uuid id PK
    string email "이메일(아이디)"
    string password_hash "비밀번호 암호화"
    datetime created_at "계정 생성 시간"
    datetime updated_at "계정 정보 수정 시간"
    datetime last_login_at "마지막 로그인 시간"
    datetirm deleted_at "탈퇴 시간"    
    string provider "소셜 로그인 제공자"
    string status "계정 상태"
    string name "이름"
    string user_name "닉네임"
    string account_number "계좌번호"
    string phone_number "전화번호"
    float manner_score "매너 점수"
    string profile_image_url "프로필 사진"
    int total_income "총 수익금"                
  }
 
  items }o..|| users : "has"
  items {
    int id PK
    uuid seller_user_id FK "대여자 id"
    int price "단위 가격"
    int security_deposit "보증금"
    string price_unit "기간 단위"
    string title "제목"
    string description "내용"
    int view_count "조회수"
    int wish_count "찜 수"
    int chat_count "채팅 수"
    datetime created_at "등록 시간"    
    datetime updated_at "수정 시간"
    datatiem deleted_at "삭제 시간"    
    string status "상태"
  }
  
  buyer_posts }o..|| users : ""
  buyer_posts }o..|| categorys : ""
  buyer_posts {
    int id PK
    uuid buyer_user_id FK "차용인 id"
    string title "제목"
    string description "내용"
    int view_count "조회수"
    datetime created_at "등록 시간"    
    datetime updated_at "수정 시간"
    datatiem deleted_at "삭제 시간"    
    string status "상태"
  }

  buyer_post_comments }o..|| users : ""
  buyer_post_comments }o..|| buyer_posts : ""
  buyer_post_comments }o..|| items : ""
  buyer_post_comments {
    int id PK
    uuid user_id FK "유저 id"
    int item_id FK "제안 아이템 id"
    int buyer_posts_id FK "포스트 id"
    string context "내용"
    datetime created_at "등록 시간"
    datetime updated_at "수정 시간"
  }

  buyer_post_images }o..|| buyer_posts : "사진"
  buyer_post_images {
    int id PK
    int buyer_posts_id FK "포스트 id"
    string image_url "이미지 경로"
    int display_order "이미지 순서"
    datetime uploaded_at "업로드 시간"
  }
  
  item_images }|..|| items : "image"
  item_images {
    int id PK
    int item_posts_id FK "게시글(아이템) id"
    string image_url "이미지 경로"
    int display_order "이미지 순서"
    datetime uploaded_at "업로드 시간"     
  }
 
  categorys }|..o{ items : ""
  categorys {
    int id PK
    string name "카테고리 이름"
  }
    
  chat_rooms }o..|| items : "talk"  
  chat_rooms {
    int id PK
    int item_id FK "아이템 id"
    int last_message_id FK "마지막 채팅 id"    
    int chat_count "메세지 수"
    datetime created_at "채팅방 생성 시간"
    datetime updated_at "마지막 활동 시간"
    datetime deleted_at "채팅방이 삭제된 시간"
  }

  chat_users }o..|| users : "chat join"
  chat_users }|..|| chat_rooms : "in user"
  chat_users {
    int id PK
    uuid user_id FK "유저 id"
    int chat_room_id FK "채팅방 id"
    datetime joined_at "채팅방 입장 시간"
    datetime left_at "채팅방 나간 시간"
    datetime last_read_at "마지막으로 채팅을 읽은 시간"
  }
  
  chat_messages }o..|| chat_rooms : "messages"
  chat_messages }o..|| chat_users : "talk content"  
  chat_messages {
    int id PK
    int chat_room_id FK "채팅방 id"
    int sender_id FK "보낸 유저 id"
    string content "내용"        
    string type "메세지 타입(글, 사진 등)"
    datetime created_at "전송 시간"
    
  }

  
  trade_offers }o..|| items : "trade offers"
  trade_offers }o..|| users : "buyer"
  trade_offers {
    int id PK
    int item_id FK "아이템 id"
    uuid buyer_id FK "차용인 id"
    int price "단위 가격"
    int security_deposit "보증금"
    string price_unit "기간 단위"
    datetime borrow_start_at "빌리는 시간"
    datetime return_at "반납 시간"
    datetime created_at "생성 시간"
    datetime updated_at "수정 시간"
    datetime accepted_at "수락 시간"
    datetime canceled_at "거절 시간"    
    string status "상태"
  }    
  
  transactions }o..|| items : ""
  transactions }o..|| users : "buyer"  
  transactions {
    int id PK
    int item_id FK "아이템 id"
    uuid buyer_id FK "차용인 id"
    int final_price "최종 거래 가격"
    int final_security_deposit "확정된 보증금"
    datetime borrowed_at "빌린 시간"
    datetime return_at "반납 시간"
    string status "상태"
  }
 
  wishlists }o..|| users : "save"
  wishlists }o..|| items : ""   
  wishlists {
    int id PK
    uuid user_id FK "유저 id"
    int item_id FK "아이템 id"
    datetime created_at "추가한 시간"
  }   
 
  reviews }o..|| users : "내가 작성한 리뷰"
  reviews }o..|| users : "나에게 작성된 리뷰"
  reviews }o..|| items : ""
  reviews {
    int id PK
    uuid seller_id FK "판매자 id"
    uuid buyer_id FK "구매자 id"
    int item_id FK "아이템 id"
    float satisfaction "만족도 (5/5)"
    enum seller_evaluation "평가 (good, bad, none)" 
    string content "리뷰 내용"
    datetime created_at "작성 시간"
    datetime updated_at "수정 시간"
  }

  review_images }o..|| reviews : ""
  review_images {
    int id PK
    int review_id FK "리뷰 id"
    string image_url "이미지 경로"
    int display_order "이미지 순서"
    datetime uploaded_at "업로드 시간"
  }  
```