# Google
## 【必須】インストール
```
./vendor/bin/sail composer require laravel/socialite 
```

## app.phpの編集
### providers内に以下を追記
```
Laravel\Socialite\SocialiteServiceProvider::class
```
### aliases内に以下を追記
```
'Socialite' => Laravel\Socialite\Facades\Socialite::class
```

## 【必須】.envにクライアントID・クライアントシークレット・REDIRECT_URIを書く
(Slackに記載)

## config/services.phpでenv情報を参照する
```
    'google' => [
        'client_id' => env('GOOGLE_CLIENT_ID'),
        'client_secret' => env('GOOGLE_CLIENT_SECRET'),
	'redirect' => env('GOOGLE_CALLBACK_URL'),
    ],
```
## Contorllerを作成
```
php artisan make:controller SnsLoginController
```

## SnsLoginControllerの内容を編集
```
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Laravel\Socialite\Facades\Socialite;

class SnsLoginController extends Controller
{
    public function getGoogleAuth()
    {
        return Socialite::driver('google')
            ->redirect();
    }

    public function authGoogleCallback()
    {
        $googleUser = Socialite::driver('google')->stateless()->user();
        $user = User::firstOrCreate([
            'email' => $googleUser->email
        ], [
            'email_verified_at' => now(),
            'google_id' => $googleUser->getId()
        ]);
        Auth::login($user, true);
        return redirect('/home');
    }
}

```


## routes/web.phpへの追記
上の方に追記
```
use App\Http\Controllers\SnsLoginController;

```

下の方に追記
```
Route::get('/auth/google', [SnsLoginController::class, 'getGoogleAuth'])->name('login.google');
Route::get('/auth/google/callback', [SnsLoginController::class, 'authGoogleCallback'])->name('login.google.callback');
```

## resources/views/auth/login.blade.phpへの追記
```
    <div class="flex items-center justify-end mt-4">
        <a href="{{ route('login.google') }}" class="ml-3 inline-flex items-center">
            <img src="https://developers.google.com/identity/images/btn_google_signin_dark_normal_web.png" style="margin-left: 3em;">
        </a>
    </div>
```

## マイグレーション
Googleのパスワードは保存しないので、tableでNull許容するようにする。
```
php artisan make:migration modify_password_column_nullable_in_users_table --table=users
```

生成されたマイグレーションファイルの中身を以下のように書き換える
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class ModifyPasswordColumnNullableInUsersTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('password')->nullable()->change();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('password')->nullable(false)->change();
        });
    }
}
```

【必須】マイグレーションする。
```
./vendor/bin/sail php artisan migrate:fresh
```

## 実装確認
login画面に遷移して、テストする。

# LINE（検証に必要な項目のみ記載）
実装方法は以下を参照
[https://github.com/SocialiteProviders/Line/tree/4.1.0](https://github.com/SocialiteProviders/Line/tree/4.1.0)

## インストール
socialiteにはデフォルトではLINEのプロバイダが含まれていないので、別途インストールする。
```
./vendor/bin/sail composer require socialiteproviders/line 
```
## .envにクライアントID・クライアントシークレット・REDIRECT_URIを書く
(Slackに記載)

## マイグレーションする。
```
./vendor/bin/sail php artisan migrate:fresh
```

## 実装確認
キャッシュの影響を避けるため、ブラウザをシークレットモードにしたうえで、login画面に遷移してテストする。
