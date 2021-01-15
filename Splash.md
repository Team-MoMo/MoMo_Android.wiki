# Splash

<br>

#### **📱 구현 화면**

<img src="https://user-images.githubusercontent.com/52772787/104734642-ea68c880-5783-11eb-9aaa-ddc01680b8ac.png" width="20%">

<br><br>

> #### 로티 애니메이션이 끝난 후에 콜백을 실행하여 애니메이션이 끝나면 화면이 전환되도록 구현

##### SplashActivity.kt

```kotlin
private fun initSplashAnimation() {
        val animationView = binding.lottieanimationSplash
        animationView.setAnimation("momo_splash.json")
        animationView.playAnimation()

        animationView.addAnimatorListener(object: Animator.AnimatorListener {
            ...
            override fun onAnimationEnd(animation: Animator?) {
                val intent = Intent(this@SplashActivity, HomeActivity::class.java)
                startActivity(intent)
                finish()
           }

    }
```