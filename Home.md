

1.
`rails  new rails101`

2.
`vim Gemfile`
加入 `gem 'bootstrap-sass`

rename `app/assets/stylesheets/application.css` `application.css.scss`
vim `application.css.scss`

加入

    @import "bootstrap-sass";
    @import "bootstrap";

3.增加 Navbar 及 Footbar
`mkdir app/views/common`

`vim app/views/common/_navbar.html.erb`

    <nav class="navbar navbar-default" role="navigation">
      <div class="container-fluid">
        <!-- Brand and toggle get grouped for better mobile display -->
        <div class="navbar-header">
          <a class="navbar-brand" href="/">Rails 101</a>
        </div>
    
        <!-- Collect the nav links, forms, and other content for toggling -->
        <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
          <ul class="nav navbar-nav navbar-right">
            <li> <%= link_to("登入", '#') %> </li>
          </ul>
        </div><!-- /.navbar-collapse -->
      </div><!-- /.container-fluid -->
    </nav>
    
`vim app/views/common/_footer.html.erb`

    <footer class="container" style="margin-top: 100px;">
      <p class="text-center">Copyright ©2016 Rails101
        <br>Design by <a href="courses.growthschool.com/courses/rails-101/" target=_new>xdite</a>
      </p>
    </footer>

4.
`vim app/views/layouts/application.html.erb`
下面內容替代 `<%= yield %>`

    <div class="container-fluid">
      <%= render "common/navbar" %>
      <%= yield %>
    </div>
    
    <%= render "common/footer" %>
5.
`rails generate controller welcome`
`touch app/views/welcome/index.html.erb`
塞進 `<h1> HelloWorld! </h1>`
修改 routes.rb ，將首頁指定於 `welcome#index` (慣例原則)

6.

