# threadtemplate
スレッドローカル
## 例

```c++
/** Test_Thread
*/
class Test_Thread
{
public:
    /** constructor
    */
    Test_Thread()
    {
    }

    /** destructor
    */
    nonvirtual ~Test_Thread()
    {
    }

public:
    /** 引数。
    */
    struct ThreadArgument
    {
        /** threadname
        */
        STLString threadname;

        /** stacksize
        */
        size_t stacksize;

        /** priority
        */
        s32 priority;

        /** constructor
        */
        ThreadArgument()
            :
            threadname("test_thread"),
            stacksize(64 * 1024),
            priority(0)
        {
        }

        /** destructor
        */
        nonvirtual ~ThreadArgument()
        {
        }
    };

    /** スレッドメイン。
    */
    void ThreadMain(ThreadArgument& a_threadargument)
    {
        ThreadSleep(1000);
        DEBUGLOG("ThreadMain\n");
    }
};
```

```c++
Test_Thread::ThreadArgument t_threadargument;
{
}
sharedptr<ThreadTemplate<Test_Thread>> t_thread(new ThreadTemplate<Test_Thread>());
t_thread->Start(t_threadargument);

DEBUGLOG("EndWait start\n");
t_thread->EndWait();
DEBUGLOG("EndWait end\n");
```