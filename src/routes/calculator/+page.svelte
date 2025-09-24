<script lang="ts">
    let number: Array<[]> = $state([])
    let result = $state()
    let currentOperate = $state()
    let operation = [
        {val: '+', text:'+'},
        {val: '-', text:'-'},
        {val: '*', text:'x'},
        {val: '/', text:':'},
        {val: '=', text:'='},
        {val: 'delete', text:'🗑️'},
    ]
    let arrayNumber = [1,2,3,4,5,6,7,8,9,0]
    
    const setNumber = (num:any) =>{
        number?.push(num)
    }
</script>
<div class="flex justify-center min-h-screen items-center bg-slate-200">
    <div class="w-[400px] h-[400px] bg-white rounded-xl p-5">
        <div class="flex justify-end bg-slate-200 rounded-xl p-5 min-h-[68px]">
            <div>
                {#if (number?.length)}
                <div class="text-sm">{result}</div>
                {/if}
                <div class="text-lg">{number?.length ? number?.join('') : result}</div>
            </div>
        </div>
        <div class="flex mt-2">
            <div class="flex gap-1 justify-center max-w-[300px] flex-wrap">
                {#each arrayNumber as num}
                    <button 
                    class="bg-slate-200 w-[70px] border p-2 cursor-pointer"
                    onclick={() => {
                        setNumber(num)
                    }}
                    >
                    {num}
                </button>
                {/each}
            </div>
            <div class="w-[90px] gap-1 flex flex-col">
                {#each operation as operate}
                     <button 
                    class="bg-slate-200 w-[90px] border p-2 cursor-pointer"
                    >
                    {operate.text}
                </button>
                {/each}
            </div>
        </div>
    </div>    
</div>
