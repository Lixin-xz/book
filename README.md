# book
为了方便班级同学借阅图书，你们小组计划开发一个简易的Web应用“图书角”。其核心功能包括：图书信息录入、图书搜索、用户借阅和归还登记。
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>班级图书角</title>
    <style>
        :root {
            --primary-color: #4a6fa5;
            --secondary-color: #6b8cbc;
            --accent-color: #ff7e5f;
            --light-color: #f5f7fa;
            --dark-color: #2c3e50;
            --success-color: #2ecc71;
            --warning-color: #f39c12;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light-color);
            color: var(--dark-color);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        header {
            background-color: var(--primary-color);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: background-color 0.3s;
        }
        
        nav ul li a:hover, 
        nav ul li a.active {
            background-color: rgba(255,255,255,0.2);
        }
        
        main {
            padding: 2rem 0;
            min-height: calc(100vh - 140px);
        }
        
        .section-title {
            margin-bottom: 1.5rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--secondary-color);
            color: var(--primary-color);
        }
        
        .card {
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            padding: 1.5rem;
            margin-bottom: 1.5rem;
        }
        
        .form-group {
            margin-bottom: 1rem;
        }
        
        label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }
        
        input, select, textarea {
            width: 100%;
            padding: 0.75rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }
        
        button {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 0.75rem 1.5rem;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1rem;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: var(--secondary-color);
        }
        
        .btn-accent {
            background-color: var(--accent-color);
        }
        
        .btn-accent:hover {
            background-color: #ff9c85;
        }
        
        .btn-success {
            background-color: var(--success-color);
        }
        
        .btn-success:hover {
            background-color: #27ae60;
        }
        
        .search-container {
            display: flex;
            gap: 10px;
            margin-bottom: 1.5rem;
        }
        
        .search-input {
            flex: 1;
        }
        
        .books-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
        }
        
        .book-card {
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            overflow: hidden;
            transition: transform 0.3s;
        }
        
        .book-card:hover {
            transform: translateY(-5px);
        }
        
        .book-cover {
            height: 180px;
            background-color: #e0e0e0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: #999;
        }
        
        .book-info {
            padding: 1rem;
        }
        
        .book-title {
            font-weight: bold;
            margin-bottom: 0.5rem;
            font-size: 1.1rem;
        }
        
        .book-author {
            color: #666;
            margin-bottom: 0.5rem;
        }
        
        .book-status {
            display: inline-block;
            padding: 0.25rem 0.5rem;
            border-radius: 4px;
            font-size: 0.8rem;
            margin-top: 0.5rem;
        }
        
        .status-available {
            background-color: #e8f5e9;
            color: var(--success-color);
        }
        
        .status-borrowed {
            background-color: #ffebee;
            color: #e74c3c;
        }
        
        .action-buttons {
            display: flex;
            gap: 0.5rem;
            margin-top: 1rem;
        }
        
        .action-buttons button {
            flex: 1;
            padding: 0.5rem;
            font-size: 0.9rem;
        }
        
        footer {
            background-color: var(--dark-color);
            color: white;
            text-align: center;
            padding: 1.5rem 0;
            margin-top: 2rem;
        }
        
        .hidden {
            display: none;
        }
        
        /* 响应式设计 */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 1rem;
                justify-content: center;
            }
            
            nav ul li {
                margin: 0 0.5rem;
            }
            
            .search-container {
                flex-direction: column;
            }
            
            .books-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">班级图书角</div>
                <nav>
                    <ul>
                        <li><a href="#" class="nav-link active" data-target="home">首页</a></li>
                        <li><a href="#" class="nav-link" data-target="add-book">录入图书</a></li>
                        <li><a href="#" class="nav-link" data-target="borrow-return">借阅/归还</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>
    
    <main>
        <div class="container">
            <!-- 首页/图书搜索 -->
            <section id="home" class="section">
                <h2 class="section-title">图书搜索</h2>
                <div class="search-container">
                    <input type="text" id="search-input" class="search-input" placeholder="输入书名、作者或ISBN进行搜索...">
                    <select id="search-category">
                        <option value="all">全部</option>
                        <option value="title">书名</option>
                        <option value="author">作者</option>
                        <option value="isbn">ISBN</option>
                    </select>
                    <button id="search-btn">搜索</button>
                </div>
                
                <h3 class="section-title">图书列表</h3>
                <div class="books-grid" id="books-container">
                    <!-- 图书卡片将通过JavaScript动态生成 -->
                </div>
            </section>
            
            <!-- 图书录入 -->
            <section id="add-book" class="section hidden">
                <h2 class="section-title">图书信息录入</h2>
                <div class="card">
                    <form id="book-form">
                        <div class="form-group">
                            <label for="book-title">书名 *</label>
                            <input type="text" id="book-title" required>
                        </div>
                        <div class="form-group">
                            <label for="book-author">作者 *</label>
                            <input type="text" id="book-author" required>
                        </div>
                        <div class="form-group">
                            <label for="book-isbn">ISBN</label>
                            <input type="text" id="book-isbn">
                        </div>
                        <div class="form-group">
                            <label for="book-publisher">出版社</label>
                            <input type="text" id="book-publisher">
                        </div>
                        <div class="form-group">
                            <label for="book-publish-date">出版日期</label>
                            <input type="date" id="book-publish-date">
                        </div>
                        <div class="form-group">
                            <label for="book-description">内容简介</label>
                            <textarea id="book-description" rows="4"></textarea>
                        </div>
                        <button type="submit" class="btn-accent">添加图书</button>
                    </form>
                </div>
            </section>
            
            <!-- 借阅/归还 -->
            <section id="borrow-return" class="section hidden">
                <h2 class="section-title">图书借阅与归还</h2>
                
                <div class="card">
                    <h3>借阅图书</h3>
                    <form id="borrow-form">
                        <div class="form-group">
                            <label for="borrow-book-select">选择图书</label>
                            <select id="borrow-book-select" required>
                                <option value="">-- 请选择要借阅的图书 --</option>
                                <!-- 选项将通过JavaScript动态生成 -->
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="borrower-name">借阅人姓名 *</label>
                            <input type="text" id="borrower-name" required>
                        </div>
                        <div class="form-group">
                            <label for="borrow-date">借阅日期</label>
                            <input type="date" id="borrow-date" required>
                        </div>
                        <button type="submit" class="btn-success">确认借阅</button>
                    </form>
                </div>
                
                <div class="card">
                    <h3>归还图书</h3>
                    <form id="return-form">
                        <div class="form-group">
                            <label for="return-book-select">选择图书</label>
                            <select id="return-book-select" required>
                                <option value="">-- 请选择要归还的图书 --</option>
                                <!-- 选项将通过JavaScript动态生成 -->
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="returner-name">归还人姓名 *</label>
                            <input type="text" id="returner-name" required>
                        </div>
                        <div class="form-group">
                            <label for="return-date">归还日期</label>
                            <input type="date" id="return-date" required>
                        </div>
                        <button type="submit" class="btn-accent">确认归还</button>
                    </form>
                </div>
            </section>
        </div>
    </main>
    
    <footer>
        <div class="container">
            <p>班级图书角 &copy; 2023 - 简易图书管理系统</p>
        </div>
    </footer>

    <script>
        // 简单的数据存储（在实际应用中，应该使用后端数据库）
        let books = JSON.parse(localStorage.getItem('books')) || [
            {
                id: 1,
                title: '三体',
                author: '刘慈欣',
                isbn: '9787536692930',
                publisher: '重庆出版社',
                publishDate: '2008-01-01',
                description: '地球往事三部曲之一，讲述了人类与三体文明之间的接触与冲突。',
                status: 'available'
            },
            {
                id: 2,
                title: '活着',
                author: '余华',
                isbn: '9787506365437',
                publisher: '作家出版社',
                publishDate: '2012-08-01',
                description: '讲述了一个人和他的命运之间的友情，这是最为感人的友情。',
                status: 'borrowed',
                borrower: '张三',
                borrowDate: '2023-05-10'
            },
            {
                id: 3,
                title: '人类简史',
                author: '尤瓦尔·赫拉利',
                isbn: '9787508647357',
                publisher: '中信出版社',
                publishDate: '2014-11-01',
                description: '从石器时代至21世纪的人类发展史，探讨了人类如何成为地球的主宰。',
                status: 'available'
            }
        ];
        
        let nextId = books.length > 0 ? Math.max(...books.map(book => book.id)) + 1 : 1;
        
        // 页面加载完成后初始化
        document.addEventListener('DOMContentLoaded', function() {
            // 初始化导航
            initNavigation();
            
            // 初始化图书列表
            renderBooks();
            
            // 初始化表单
            initForms();
            
            // 初始化借阅/归还选项
            updateBorrowReturnOptions();
            
            // 设置默认日期为今天
            setDefaultDates();
        });
        
        // 初始化导航
        function initNavigation() {
            const navLinks = document.querySelectorAll('.nav-link');
            
            navLinks.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    // 更新活动链接
                    navLinks.forEach(l => l.classList.remove('active'));
                    this.classList.add('active');
                    
                    // 显示对应部分
                    const target = this.getAttribute('data-target');
                    document.querySelectorAll('.section').forEach(section => {
                        section.classList.add('hidden');
                    });
                    document.getElementById(target).classList.remove('hidden');
                });
            });
        }
        
        // 渲染图书列表
        function renderBooks(filteredBooks = null) {
            const booksContainer = document.getElementById('books-container');
            const booksToRender = filteredBooks || books;
            
            booksContainer.innerHTML = '';
            
            if (booksToRender.length === 0) {
                booksContainer.innerHTML = '<p class="no-books">暂无图书数据</p>';
                return;
            }
            
            booksToRender.forEach(book => {
                const bookCard = document.createElement('div');
                bookCard.className = 'book-card';
                
                const statusClass = book.status === 'available' ? 'status-available' : 'status-borrowed';
                const statusText = book.status === 'available' ? '可借阅' : '已借出';
                
                bookCard.innerHTML = `
                    <div class="book-cover">📚</div>
                    <div class="book-info">
                        <div class="book-title">${book.title}</div>
                        <div class="book-author">${book.author}</div>
                        <div class="book-status ${statusClass}">${statusText}</div>
                        <div class="action-buttons">
                            ${book.status === 'available' ? 
                                `<button class="borrow-btn" data-id="${book.id}">借阅</button>` : 
                                `<button class="return-btn" data-id="${book.id}">归还</button>`
                            }
                        </div>
                    </div>
                `;
                
                booksContainer.appendChild(bookCard);
            });
            
            // 添加借阅/归还按钮事件
            document.querySelectorAll('.borrow-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const bookId = parseInt(this.getAttribute('data-id'));
                    showBorrowForm(bookId);
                });
            });
            
            document.querySelectorAll('.return-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const bookId = parseInt(this.getAttribute('data-id'));
                    showReturnForm(bookId);
                });
            });
        }
        
        // 初始化表单
        function initForms() {
            // 图书录入表单
            document.getElementById('book-form').addEventListener('submit', function(e) {
                e.preventDefault();
                addBook();
            });
            
            // 借阅表单
            document.getElementById('borrow-form').addEventListener('submit', function(e) {
                e.preventDefault();
                borrowBook();
            });
            
            // 归还表单
            document.getElementById('return-form').addEventListener('submit', function(e) {
                e.preventDefault();
                returnBook();
            });
            
            // 搜索功能
            document.getElementById('search-btn').addEventListener('click', searchBooks);
            document.getElementById('search-input').addEventListener('keyup', function(e) {
                if (e.key === 'Enter') {
                    searchBooks();
                }
            });
        }
        
        // 添加新书
        function addBook() {
            const title = document.getElementById('book-title').value;
            const author = document.getElementById('book-author').value;
            const isbn = document.getElementById('book-isbn').value;
            const publisher = document.getElementById('book-publisher').value;
            const publishDate = document.getElementById('book-publish-date').value;
            const description = document.getElementById('book-description').value;
            
            const newBook = {
                id: nextId++,
                title,
                author,
                isbn,
                publisher,
                publishDate,
                description,
                status: 'available'
            };
            
            books.push(newBook);
            saveBooks();
            
            // 重置表单
            document.getElementById('book-form').reset();
            
            // 更新显示
            renderBooks();
            updateBorrowReturnOptions();
            
            alert('图书添加成功！');
        }
        
        // 借阅图书
        function borrowBook() {
            const bookId = parseInt(document.getElementById('borrow-book-select').value);
            const borrowerName = document.getElementById('borrower-name').value;
            const borrowDate = document.getElementById('borrow-date').value;
            
            const book = books.find(b => b.id === bookId);
            if (book && book.status === 'available') {
                book.status = 'borrowed';
                book.borrower = borrowerName;
                book.borrowDate = borrowDate;
                
                saveBooks();
                
                // 重置表单
                document.getElementById('borrow-form').reset();
                setDefaultDates();
                
                // 更新显示
                renderBooks();
                updateBorrowReturnOptions();
                
                alert('借阅成功！');
            } else {
                alert('借阅失败，图书可能已被借出或不存在！');
            }
        }
        
        // 归还图书
        function returnBook() {
            const bookId = parseInt(document.getElementById('return-book-select').value);
            const returnerName = document.getElementById('returner-name').value;
            const returnDate = document.getElementById('return-date').value;
            
            const book = books.find(b => b.id === bookId);
            if (book && book.status === 'borrowed' && book.borrower === returnerName) {
                book.status = 'available';
                delete book.borrower;
                delete book.borrowDate;
                
                saveBooks();
                
                // 重置表单
                document.getElementById('return-form').reset();
                setDefaultDates();
                
                // 更新显示
                renderBooks();
                updateBorrowReturnOptions();
                
                alert('归还成功！');
            } else {
                alert('归还失败，请检查图书状态和借阅人姓名！');
            }
        }
        
        // 搜索图书
        function searchBooks() {
            const query = document.getElementById('search-input').value.toLowerCase();
            const category = document.getElementById('search-category').value;
            
            if (!query) {
                renderBooks();
                return;
            }
            
            const filteredBooks = books.filter(book => {
                if (category === 'all') {
                    return book.title.toLowerCase().includes(query) || 
                           book.author.toLowerCase().includes(query) || 
                           (book.isbn && book.isbn.includes(query));
                } else if (category === 'title') {
                    return book.title.toLowerCase().includes(query);
                } else if (category === 'author') {
                    return book.author.toLowerCase().includes(query);
                } else if (category === 'isbn') {
                    return book.isbn && book.isbn.includes(query);
                }
                return false;
            });
            
            renderBooks(filteredBooks);
        }
        
        // 更新借阅/归还选项
        function updateBorrowReturnOptions() {
            const borrowSelect = document.getElementById('borrow-book-select');
            const returnSelect = document.getElementById('return-book-select');
            
            // 清空选项（保留第一个提示选项）
            while (borrowSelect.children.length > 1) {
                borrowSelect.removeChild(borrowSelect.lastChild);
            }
            
            while (returnSelect.children.length > 1) {
                returnSelect.removeChild(returnSelect.lastChild);
            }
            
            // 添加可借阅的图书到借阅选项
            books.filter(book => book.status === 'available').forEach(book => {
                const option = document.createElement('option');
                option.value = book.id;
                option.textContent = `${book.title} - ${book.author}`;
                borrowSelect.appendChild(option);
            });
            
            // 添加已借出的图书到归还选项
            books.filter(book => book.status === 'borrowed').forEach(book => {
                const option = document.createElement('option');
                option.value = book.id;
                option.textContent = `${book.title} - ${book.author} (借阅人: ${book.borrower})`;
                returnSelect.appendChild(option);
            });
        }
        
        // 显示借阅表单（从图书卡片点击）
        function showBorrowForm(bookId) {
            // 切换到借阅/归还页面
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
            document.querySelector('[data-target="borrow-return"]').classList.add('active');
            
            document.querySelectorAll('.section').forEach(section => {
                section.classList.add('hidden');
            });
            document.getElementById('borrow-return').classList.remove('hidden');
            
            // 设置选中的图书
            document.getElementById('borrow-book-select').value = bookId;
        }
        
        // 显示归还表单（从图书卡片点击）
        function showReturnForm(bookId) {
            // 切换到借阅/归还页面
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
            document.querySelector('[data-target="borrow-return"]').classList.add('active');
            
            document.querySelectorAll('.section').forEach(section => {
                section.classList.add('hidden');
            });
            document.getElementById('borrow-return').classList.remove('hidden');
            
            // 设置选中的图书
            document.getElementById('return-book-select').value = bookId;
            
            // 自动填写借阅人姓名
            const book = books.find(b => b.id === bookId);
            if (book && book.borrower) {
                document.getElementById('returner-name').value = book.borrower;
            }
        }
        
        // 设置默认日期为今天
        function setDefaultDates() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('borrow-date').value = today;
            document.getElementById('return-date').value = today;
            document.getElementById('book-publish-date').value = '';
        }
        
        // 保存图书数据到本地存储
        function saveBooks() {
            localStorage.setItem('books', JSON.stringify(books));
        }
    </script>
</body>
</html>
