### 접근제한 설정
    
- React Router의 개인 경로는 사용자가 경로를 방문할 수 있는 권한이 필요합니다. 이때 사용자가 특정 페이지에 대한 권한이 없으면 액세스할 수 없습니다.
    
    <code>PrivateRoutes</code>라는 구성 요소를 만든 후 이를 사용해 사용자 권한 및 인증 상태를 확인합니다. 
    
    로그인 해야 접근 가능한 페이지와 로그인을 하지 않은 경우 접근 가능한 페이지를 구분하기 위해 Private Router를 사용했습니다.

    <br>

    
    - **routes**
        
        authorization(인증)이 true일 경우 PrivateRoutes가 실행됩니다. 인증이 이루어지지 않은 경우에는 PrivateRoutesRev가 실행됩니다.
        
        여기서 authorization는 리소스에 액세스할 수 있는 권한을 부여하는 프로세스, 즉 권한이 있는 유저인지 확인하는 절차입니다.
        
        PrivateRoutes와 PrivateRoutesRev일 때 실행되는 Route는 App.jsx에 정리되어 있습니다.

        <br>

        - privateRoutes.jsx
        
        ```jsx
        import { Navigate, Outlet } from 'react-router-dom';
        
        const PrivateRoutes = ({ authorization }) => {
          return authorization ? <Navigate to='/' /> : <Outlet />;
        };
        
        export default PrivateRoutes;
        ```
        
        - privateRoutesRev.jsx
        
        ```jsx
        import { Navigate, Outlet } from 'react-router-dom';
        
        const PrivateRoutesRev = ({ authorization }) => {
          return authorization ? <Outlet /> : <Navigate to='/' />;
        };
        
        export default PrivateRoutesRev;
        ```
    <br>
   
    - **App.jsx**

        - 로그인 여부에 상관없이 접속 가능한 페이지
        
        ```jsx
        <Route path='/' element={<SplashPage />} />
        ```

        - 로그인을 하지 않은 경우에만 접근 가능한 페이지
        
        ```jsx
        <Route element={<PrivateRoutes authorization={isLoginState} />}>
          <Route path='/emailLogin' element={<EmailLogin />} />
          <Route path='/join/*'>
            <Route index element={<JoinPage />} />
            <Route path='profileSetting' element={<ProfileSetting />} />
          </Route>
        </Route>
        ```

        - 로그인을 해야만 접근 가능한 페이지
        
        ```jsx
        <Route element={<PrivateRoutesRev authorization={isLoginState} />}>
          <Route path='/home' element={<Home />} />
          <Route path='/search' element={<Search />} />
          <Route path='/profile/*'>
            <Route path=':id' element={<Profile />} />
            <Route path=':id/editProfile' element={<ProfileEdit />} />
            <Route path=':id/followings' element={<FollowingList />} />
            <Route path=':id/followers' element={<FollowerList />} />
            <Route path=':id/addProduct' element={<AddProduct />} />
            <Route path=':id/editProduct/:productId' element={<ProductEdit />} />
            <Route path='*' element={<Page404 />} />
          </Route>
          <Route path='/post/*'>
            <Route path='upload' element={<PostUpload />} />
            <Route path=':id' element={<PostDetail />} />
            <Route path=':id/editPost' element={<PostEdit />} />
            <Route path='*' element={<Page404 />} />
          </Route>
          <Route path='/chat' element={<ChatList />} />
          <Route path='/chat/:id' element={<ChatRoom />} />
          <Route path='/*' element={<Page404 />} />
        </Route>
        ```
      <br>
    - **isLogin**
        
        
        - LoginData.js : 로컬스토리지에 로그인 상태 저장(isLogin)
        
        ```jsx
        import { atom } from 'recoil';
        import { recoilPersist } from 'recoil-persist';
        import logoProfile from '../assets/logo-profile.svg';
        
        // 로컬스토리지 저장
        const { persistAtom } = recoilPersist();
        
        export const isLogin = atom({
          key: 'isLogin',
          default: false,
          effects_UNSTABLE: [persistAtom],
        });
        ```
        
        - emailLogin.jsx : 로그인 form 제출시 isLogin을 true로 변경 후 home 페이지로 이동
        
        ```jsx
        // LoginData.jsx
        const { persistAtom } = recoilPersist();
        export const isLogin = atom({
          key: 'isLogin',
          default: false,
          effects_UNSTABLE: [persistAtom],
        });
        
        // emailLogin.jsx
        const handleSubmit = async (e) => {
            e.preventDefault();
            if (btnActive === true) {
              const data = await emailLoginAPI(email, password);
        
              if (data.message === '이메일 또는 비밀번호가 일치하지 않습니다.') {
                setIsPasswordRed(true);
                setPasswordError('이메일 또는 비밀번호가 일치하지 않습니다.');
              } else {
                localStorage.setItem('token', data.user.token);
                setUsernameData(data.user.username);
                setEmailData(data.user.email);
                setPasswordData(data.user.password);
                setAccountNameData(data.user.accountname);
                setIntroData(data.user.intro);
                setProfileImageData(data.user.image);
                setIsLoginState(true);
                navigate('/home', {
                  state: {
                    email,
                    password,
                  },
                });
              }
            }
          };
        ```