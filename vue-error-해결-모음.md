
1. tslint error
'parentMessage' 는 초기화되지 않았으며 생성자가 정의되지 않아서 발생하는 오류
```
ERROR in D:/vue-project/vue-study/src/components/children.vue(12,13):
12:13 Property 'parentMessage' has no initializer and is not definitely assigned in the constructor.
    10 |     @Component
    11 |     export default class Children extends Vue {
  > 12 |         @Prop() parentMessage: string;
       |             ^
    13 |     }
    14 | </script>
Version: typescript 4.1.6, tslint 5.20.1
```
**원인**
tsconfig.json 파일에 compilerOptions의 strict가 true로 설정되어 있기 때문에 발생
```json
 "compilerOptions": {
    "target": "es5",
    "module": "esnext",
    **"strict": true,**

```

**해결**
1. strict: false 로 변경
2. 문제가 되는 변수를 optional하게 변경
```typescript
<script lang="ts">
    import {Component, Prop, Vue} from 'vue-property-decorator'

    @Component
    export default class Children extends Vue {
        @Prop() parentMessage?: string;
    }
</script>
```